# MediaDesk 发布仓库

桌面端和安卓端**共用的唯一下载地址**。源码在私有仓库 `sad13147/MediaDesk`（两端已合并成一个仓库）。

## 下载

| 平台 | 直链 |
| --- | --- |
| Android | `https://gitee.com/sad13147/mediadesk-release/raw/master/apk/MediaDesk.apk` |
| Windows | `https://gitee.com/sad13147/mediadesk-release/raw/master/desktop/MediaDesk.exe` |

GitHub 镜像（Gitee 打不开时用，内容同源）：
`https://raw.githubusercontent.com/sad13147/MediaDesk-release/main/apk/MediaDesk.apk`、
`.../main/desktop/MediaDesk.exe`；需要代理时前面套 `https://ghproxy.net/`。

## 文件

- `apk/MediaDesk.apk` —— 安卓当前版本安装包（正式签名，证书 `CN=MediaDesk`，可覆盖安装升级）
- `desktop/MediaDesk.exe` —— 桌面端当前版本，免安装，双击运行
- `version.json` —— 两端共用的更新清单：顶层是安卓字段（App「检查更新」读 `version` / `apk` / `page`），`desktop` 是桌面字段
- `srcmap.json` —— 音源表（App 启动时拉取，带签名校验，私钥不在仓库里）
- `apk/archive/` —— 历史安装包留档

## 发新版

1. 源码仓库出包：桌面 `build.ps1` 得 `MediaDesk.exe`；安卓取 CI 产物 `MediaDesk-apk`
2. 覆盖 `desktop/MediaDesk.exe` / `apk/MediaDesk.apk`，旧安卓包挪进 `apk/archive/`
3. 改 `version.json`（顶层安卓字段 + `desktop.version`）
4. **两条远端都要推**：Gitee `master`（主下载地址）和 GitHub `main`（镜像）

```bash
git push origin master   # gitee
git push gh main         # github
```
