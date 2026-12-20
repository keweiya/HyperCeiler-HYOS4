# HyperCeiler-HYOS4（补丁仓库）

本仓库**不保存 HyperCeiler 源码**，只保存补丁和构建用 workflow：

1. GitHub Actions 从 [`ReChronoRain/HyperCeiler`](https://github.com/ReChronoRain/HyperCeiler) 拉取上游源码（默认取默认分支的最新提交）；
2. 依次套用 `patches/*.patch`；
3. 用仓库密钥签名并 `assembleCanary`，APK 作为 artifact 上传。

## 目录

```
.github/workflows/build.yml   拉上游（默认最新）→ 打补丁 → 构建 → 上传 APK
patches/                      三个补丁，按文件名顺序套用
docs/                         功能说明与验证记录（HyperCeiler-r4801-三功能说明.md）
```

## 补丁内容

| 补丁 | 作用 |
| --- | --- |
| `0001-feat-systemui-let-dual-row-signal-stack-with-non-WiFi.patch` | SystemUI：双排信号与「非 WiFi 下始终显示」可叠加，去掉互斥 |
| `0002-fix-module-stop-flagging-self-built-packages-as-bad-signatures.patch` | 模块：去掉自编译包的「签名校验失败」首页横幅 |
| `0003-fix-module-declare-static-scope-so-LSPosed-loads-into.patch` | 模块：`staticScope=true` / `minApiVersion=102`，否则 LSPosed 不会注入由 hyos_spawner 拉起的桌面进程，桌面类功能不生效 |

> 原先的四个补丁已被上游吸收，已从本仓库移除：
>
> - 桌面「自动关闭文件夹」（0001/0004 的 port 与 `isFolderClingOpen` 保护门修复）——上游自 2026-12 起已原生实现并继续演进；
> - 安装器云控检测重写（原 0006）——上游已重写该规则（`DisableCloudCheck.kt`，按结构定位取数方法）。

细节与真机验证方法见 [docs/HyperCeiler-r4801-三功能说明.md](docs/HyperCeiler-r4801-三功能说明.md)（该文档是 r4801 时期的历史记录，补丁编号以本 README 为准）。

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
