# MediaDesk 发布仓库

Windows 桌面版视频下载器 **MediaDesk** 的唯一下载地址。源码在 `sad13147/MediaDesk`。

当前版本：**1.0.5（仅桌面端）**。1.0.0 起不再提供安卓包与音源表，仓库里只有桌面版。

## 下载

| 平台 | 直链 |
| --- | --- |
| Windows | `https://gitee.com/sad13147/mediadesk-release/raw/master/desktop/MediaDesk-1.0.5-win64.zip` |

Windows 包是免安装 zip，解压双击 `MediaDesk.exe` 即用（Gitee raw 对超过 10 MB 的文件一律 403，所以用 zip 分发）。

GitHub 镜像（Gitee 打不开时用，内容同源）：
`https://raw.githubusercontent.com/sad13147/MediaDesk-release/main/desktop/MediaDesk-1.0.5-win64.zip`；需要代理时前面套 `https://ghproxy.net/`。

## 1.0.5 更新了什么

- **账号管理**：自动拉取并展示获赞、粉丝、关注、作品、播放、喜欢、收藏、稍后再看等账号统计；「导出账号数据」导出这些统计（CSV，不含 cookie）。
- **主页批量**：缓存上次抓取（再次加载先显示缓存并在后台刷新）、「只看未下载」、新作品 NEW 标记、已缓存博主快捷切换（按博主归类）。
- **历史记录**：新增今天 / 近 7 天 / 近 30 天时间筛选；批量管理支持批量删除与批量重试失败项；显示下载量与总大小统计。
- **任务队列**：暂停 / 继续（当前任务完成后暂停）、停止安全收尾且中断任务回到等待可续、失败任务一键重试、全局限速（不限 / 512KB/s–10MB/s）、下载完成系统通知。
- **下载整理**：保存目录支持 博主 / 平台/博主 / 平台/博主/日期；可配置文件名模板（`{author} {title} {platform} {date} {id} {shortid}`）；下载时自动维护 `文案清单.csv`（标题、作者、点赞、评论、分享、播放等）。

此前版本（1.0.0–1.0.4）已包含：彻底删除音乐/安卓/字幕转写、主页流式分页加载、批量链接、并发队列与画质选择、抖音扫码登录、下载历史搜索/筛选/按博主分类/导出 CSV、账号登录态管理。

## 文件

| 路径 | 说明 |
| --- | --- |
| `desktop/MediaDesk-1.0.5-win64.zip` | 桌面端当前版本，免安装 |
| `version.json` | 版本清单（`version` / `notes` / `desktop.version` / `desktop.zip`） |

## 发新版

1. 源码仓库出包：`pwsh -NoProfile -File .\build.ps1`
2. 把新的 `MediaDesk.exe` 放进新目录压成 `desktop/MediaDesk-<版本>-win64.zip`，删除旧 zip
3. 改 `version.json`（`version`、`notes`、`desktop.version`、`desktop.zip`）
4. **两条远端都要推**：Gitee `master`（主下载地址）和 GitHub `main`（镜像）

```bash
git push origin master   # gitee
git push gh main         # github
```
