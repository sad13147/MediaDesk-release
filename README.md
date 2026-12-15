# MediaDesk 发布仓库

桌面端和安卓端**共用的唯一下载地址**。源码在私有仓库 `sad13147/MediaDesk`（两端已合并成一个仓库）。

当前版本：**两端都是 0.9.01**（安卓 `versionCode 14`，桌面 `MediaDesk.exe` 内嵌 `0.9.01`）。

## 下载

| 平台 | 直链 |
| --- | --- |
| Android | `https://gitee.com/sad13147/mediadesk-release/raw/master/apk/MediaDesk.apk` |
| Windows | `https://gitee.com/sad13147/mediadesk-release/raw/master/desktop/MediaDesk-0.9.01-win64.zip` |

Windows 包是 zip（解压双击 `MediaDesk.exe` 即用）：Gitee 的 raw 直链对超过 10 MB 的文件一律 403，16 MB 的裸 exe 传上去也下不动，压成 6.8 MB 的 zip 才能和安卓包放在同一个仓库、同一个域名下。

GitHub 镜像（Gitee 打不开时用，内容同源）：
`https://raw.githubusercontent.com/sad13147/MediaDesk-release/main/apk/MediaDesk.apk`、
`.../main/desktop/MediaDesk-0.9.01-win64.zip`；需要代理时前面套 `https://ghproxy.net/`。

## 文件

| 路径 | 说明 |
| --- | --- |
| `apk/MediaDesk.apk` | 安卓当前版本，正式签名 `CN=MediaDesk`（SHA-256 `306CA09D…55654`），可覆盖安装升级 |
| `desktop/MediaDesk-0.9.01-win64.zip` | 桌面端当前版本，免安装 |
| `version.json` | 两端共用清单：顶层是安卓字段（`version` / `apk` / `page`），`desktop` 是桌面字段 |
| `srcmap.json` | 音源表，App 启动时拉取并验签，私钥不在仓库里 |
| `apk/archive/` | 历史安卓包（0.8.3 两次构建） |
| `desktop/archive/` | 历史桌面包（0.9.0） |

## 发新版

1. 源码仓库出包：桌面 `build.ps1`；安卓取 CI 产物 `MediaDesk-apk`（Actions → 运行详情 → Artifacts）
2. 覆盖 `apk/MediaDesk.apk` / `desktop/MediaDesk-<版本>-win64.zip`，旧包挪进对应 `archive/`
3. 改 `version.json`：顶层安卓字段 + `desktop.version` / `desktop.zip`
4. **两条远端都要推**：Gitee `master`（主下载地址）和 GitHub `main`（镜像）

```bash
git push origin master   # gitee
git push gh main         # github
```

## 校验

- 安卓：`apksigner verify --print-certs apk/MediaDesk.apk`，证书主体应为 `CN=MediaDesk, O=MediaDesk, C=CN`
- 桌面：`MediaDesk.exe` 标题栏与启动日志第一行打印版本号 + 提交号，与源码仓库 tag/HEAD 对得上
