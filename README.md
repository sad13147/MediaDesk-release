# MediaDesk 发布仓库

这里只放安卓安装包和更新清单，源码在私有仓库 `sad13147/media-desk`。

- `version.json` —— App「我的 → 检查更新」读取的清单（匿名可读，不用登录）
- `apk/MediaDesk.apk` —— 当前版本安装包

下载直链：`https://gitee.com/sad13147/mediadesk-release/raw/master/apk/MediaDesk.apk`

发新版流程：CI 出包 → 覆盖 `apk/MediaDesk.apk` → 改 `version.json` 的 `version` 和 `notes` → push。
