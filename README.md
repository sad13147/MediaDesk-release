# MediaDesk 发布仓库

桌面端和安卓端**共用的唯一下载地址**。源码在 `sad13147/MediaDesk`（两端已合并成一个仓库，内核只有一份 `core/`）。

当前版本：**两端都是 0.9.03**（安卓 `versionCode 16`，桌面 `MediaDesk.exe` 内嵌 `0.9.03`）。

## 下载

| 平台 | 直链 |
| --- | --- |
| Android | `https://gitee.com/sad13147/mediadesk-release/raw/master/apk/MediaDesk.apk` |
| Windows | `https://gitee.com/sad13147/mediadesk-release/raw/master/desktop/MediaDesk-0.9.03-win64.zip` |

Windows 包是 zip（解压双击 `MediaDesk.exe` 即用）：Gitee 的 raw 直链对超过 10 MB 的文件一律 403，16 MB 的裸 exe 传上去也下不动，压成 6.9 MB 的 zip 才能和安卓包放在同一个仓库、同一个域名下。

GitHub 镜像（Gitee 打不开时用，内容同源）：
`https://raw.githubusercontent.com/sad13147/MediaDesk-release/main/apk/MediaDesk.apk`、
`.../main/desktop/MediaDesk-0.9.03-win64.zip`；需要代理时前面套 `https://ghproxy.net/`。

## 0.9.03 更新了什么

**汽水音乐从"只认链接"升级成和网易云/QQ 同等级的音源**：

- 搜索：新增汽水公开目录搜索，既能单独搜（搜索栏的"汽水"频道），也会出现在六源聚合结果里（波点·酷我·咪咕·QQ·网易云·汽水并行）
- 导入：汽水歌单链接、汽水单曲分享链接都能直接导入，单曲链接会生成"一条歌的歌单"
- 下载：免费曲目直接拿汽水原音（约 132K AAC / `.m4a`，带逐句歌词），会员曲目只有 60 秒片段时自动换源找整首
- 元数据：封面、时长、会员标记（`汽水·会员曲`）齐全，和别的源一样显示

## 文件

| 路径 | 说明 |
| --- | --- |
| `apk/MediaDesk.apk` | 安卓当前版本，正式签名 `CN=MediaDesk`（SHA-256 `306CA09D…55654`），可覆盖安装升级 |
| `desktop/MediaDesk-0.9.03-win64.zip` | 桌面端当前版本，免安装 |
| `version.json` | 两端共用清单：顶层是安卓字段（`version` / `apk` / `page`），`desktop` 是桌面字段 |
| `srcmap.json` | 音源表（0.9.03 起 28 条，含 `soda.search`），App 启动时拉取并验签，私钥不在仓库里 |
| `apk/archive/` | 历史安卓包（0.8.3×2、0.9.01、0.9.02） |
| `desktop/archive/` | 历史桌面包（0.9.0、0.9.01、0.9.02） |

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
- 桌面：`MediaDesk.exe` 标题栏与启动日志第一行打印版本号 + 提交号，与源码仓库 HEAD 对得上
