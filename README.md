# HyperCeiler-HYOS4（补丁仓库）

本仓库**不保存 HyperCeiler 源码**，只保存补丁和构建用 workflow：

1. GitHub Actions 从 [`ReChronoRain/HyperCeiler`](https://github.com/ReChronoRain/HyperCeiler) 拉取上游源码（默认取默认分支的最新提交）；
2. 依次套用 `patches/*.patch`；
3. 用仓库密钥签名并 `assembleCanary`，APK 作为 artifact 上传。

## 目录

```
.github/workflows/build.yml   拉上游（默认最新）→ 打补丁 → 构建 → 上传 APK
patches/                      补丁，按文件名顺序套用
```

## 补丁内容

| 补丁 | 作用 |
| --- | --- |
| `0001-feat-systemui-let-dual-row-signal-stack-with-non-WiFi.patch` | SystemUI：双排信号与「非 WiFi 下始终显示」可叠加，去掉互斥 |
| `0002-fix-module-stop-flagging-self-built-packages-as-bad-signatures.patch` | 模块：去掉自编译包的「签名校验失败」首页横幅 |
| `0003-fix-module-declare-static-scope-so-LSPosed-loads-into.patch` | 模块：`staticScope=true` / `minApiVersion=102`，否则 LSPosed 不会注入由 hyos_spawner 拉起的桌面进程，桌面类功能不生效 |
| `0005-fix-home-use-stock-folder-animation.patch` | 桌面：HYOS4 极简文件夹模式——禁用所有改写文件夹预览/动画坐标的常驻 bank，保留系统原版打开/关闭文件夹动画 |
| `0006-fix-home-limit-folder-column-patch-to-layout.patch` | 桌面：文件夹列数补丁只改布局读取点，动画/预览/索引等其余列数读取保持系统原版 |
| `0008-fix-home-disable-folder-layout-and-columns.patch` | 桌面：禁用 HyperCeiler 自带的文件夹布局 bank 与列数补丁（由下方 0014 的独立原生补丁接管） |

### 文件夹功能说明（HyperCeiler 原生补丁，0014）

- 实现位置：`libHyperCeilerNative` 新增 `home_folder_probe.cpp`（由 FolderProbe 移植），在 `on_library_loaded(libapp.so)` 时对 Flutter AOT 打补丁；
- 功能：文件夹列数、占满宽度（格宽公式）、水平边距、行间距、固定 6 行高度 624.765、6 行上限（rowcap + getCount clamp 24）、viewport clamp 绕过；
- 标题居中：启用 HyperCeiler 自带独立标题居中 bank（`bind_folder_title_center`，slots 4/5/7）；
- 配置来源：HyperCeiler 自己的布局配置（`home_layout::query_bootstrap_config`）——列数 `tweaks.folder_cols`、占满宽度 `folder.full_width`、水平边距 `folder.padding_enabled/phone_padding`、行间距 `knobs[FolderRowSpacing]`、标题居中 `folder.title_center`；
- 不需要 `config.txt`，不需要任何外部 `.so` 库；
- 打完补丁后把 libapp 代码页恢复为 R-X（否则 HyperCeiler 自己其它桌面功能的 Dart 镜像发现会失败）；
- **0015 修复**：`hc_folder_probe_watch` 补丁看门狗——0014 的补丁是一次性的（libapp.so 加载时打），之后系统回收代码页（madvise/页覆盖）会把 rowcap/viewport/columns/cave 桩全部还原，表现为「文件夹六行过几分钟自己变回五行」。0015 把所有写入位置（6 个 rowcap 字、viewport clamp、columns 字、gridheight/width 的 cave 桩与跳转）登记进注册表，由 HomeLayoutEngine 的 MonitorLoop 每 1.5s 巡检并用 `process_vm_readv` 安全读比对，被回收就原样重写（幂等，含列数热更新）；`refresh: columns` 与看门狗用同一把锁串行。
> 原先的四个补丁已被上游吸收，已从本仓库移除：
>
> - 桌面「自动关闭文件夹」（0001/0004 的 port 与 `isFolderClingOpen` 保护门修复）——上游自 2026-12 起已原生实现并继续演进；
> - 安装器云控检测重写（原 0006）——上游已重写该规则（`DisableCloudCheck.kt`，按结构定位取数方法）。
## 怎么跑

- **自动**：往 `main` 推送 `patches/`、`README.md` 或 workflow 的改动会自动触发，同样使用上游最新提交。
- **手动**：Actions → `Build patched HyperCeiler` → Run workflow。
  - `upstream_ref` 留空 = 使用上游默认分支的**最新提交**（每次运行现场解析上游 HEAD，不写死任何基线）；
  - 也可以填上游的 commit / tag / branch 来复现旧构建或测试上游某个版本（补丁对不上会直接失败并打印冲突文件）；
  - `task` 可选 `assembleCanary`（默认）或 `assembleDebug`。

运行日志的 Summary 会记录本次实际检出的上游 commit。构建完成后在该次 run 的 Artifacts 里下载 APK。

## 需要的仓库 secrets

| Secret | 用途 |
| --- | --- |
| `KEY_STORE_PASSWORD` / `ALIAS` / `SIGNING_KEY` | 签名（`SIGNING_KEY` 是 keystore 的 base64）。不配则回退 debug 签名，覆盖安装会签名冲突 |
| `GIT_ACTOR` / `GIT_TOKEN` | 拉取 `com.sevtinge.hyperceiler` 的 GitHub Packages 依赖（`read:packages`） |

## 上游更新后怎么维护补丁

点击 action 永远取上游最新，所以**上游改动导致补丁对不上时构建会失败**，需要 rebase：

```bash
git clone https://github.com/ReChronoRain/HyperCeiler.git hc
cd hc
git checkout <new-upstream-commit>
git am /path/to/patches/*.patch          # 冲突就手工解决后 git am --continue
git format-patch <new-upstream-commit>..HEAD -o /path/to/this-repo/patches --no-signature
```

替换 `patches/` 里的文件后推送即可；若某项改动上游已经做了，就删掉对应补丁，不必重复打。

## 说明

- 本仓库与 HyperCeiler 上游、LSPosed 无隶属关系，仅用于个人构建。
