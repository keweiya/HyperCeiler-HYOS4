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
| `0008-fix-home-disable-folder-layout-and-columns.patch` | 桌面：禁用 HyperCeiler 自带的文件夹布局 bank 与列数补丁（交由米客原生库接管） |
| `0009-feat-home-port-miku-folder-backend.patch` | 桌面：内置米客（Pengeek）`libpengeek_native.so`（配置路径改读 `com.sevtinge.hyperceiler`），经 `META-INF/xposed/native_init.list` 随模块加载 |
| `0010-fix-home-folder-settings-mirror.patch` | 模块：`MikuFolderConfig` 把 HyperCeiler 文件夹偏好镜像写入 `config.txt`，偏好变更/界面停止时立即刷新 |
| `0011-feat-home-limit-folder-ui-to-miku-options.patch` | 模块：文件夹设置页只保留米客库支持的选项——文件夹列数（3–6）、占满屏幕宽度、标题居中 |
| `0013-fix-home-load-miku-backend-after-storage-ready.patch` | 桌面：米客库配置改读桌面自身 DE 目录副本（`/data/user_de/0/com.miui.home/files/hc_folder_config.txt`，开机解锁前也可读），启动时先把 HyperCeiler 的 config.txt 同步过去；不再由 LSPosed 在进程启动时无条件加载米客库，改由 `libHyperCeilerNative` 在配置可读时 `dlopen` 并转发库加载回调——开机即生效、无需重启桌面、用户无感 |

### 文件夹功能说明（米客原生库）

- 设置入口：HyperCeiler → 桌面 → 文件夹（列数 / 占满屏幕宽度 / 标题位置）。
- 配置链路：HyperCeiler 偏好 → `MikuFolderConfig` → `/storage/emulated/0/Android/media/com.sevtinge.hyperceiler/config.txt`（`PengeekNativeConfig/1` 格式，字段 `folder_columns`、`folder_width`、`folder_title_center`）→ 桌面进程启动时由米客原生库读取并 patch。
- 改完设置后**只需重启桌面**（杀 `com.miui.home`），无需重启手机。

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
