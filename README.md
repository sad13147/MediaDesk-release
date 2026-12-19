# MediaDesk 发布仓库

Windows 桌面版视频下载器 **MediaDesk** 的唯一下载地址。源码在 `sad13147/MediaDesk`。

当前版本：**1.0.4（仅桌面端）**。1.0.0 起不再提供安卓包与音源表，仓库里只有桌面版。

## 下载

| 平台 | 直链 |
| --- | --- |
| Windows | `https://gitee.com/sad13147/mediadesk-release/raw/master/desktop/MediaDesk-1.0.4-win64.zip` |

Windows 包是免安装 zip，解压双击 `MediaDesk.exe` 即用（Gitee raw 对超过 10 MB 的文件一律 403，所以用 zip 分发）。

GitHub 镜像（Gitee 打不开时用，内容同源）：
`https://raw.githubusercontent.com/sad13147/MediaDesk-release/main/desktop/MediaDesk-1.0.4-win64.zip`；需要代理时前面套 `https://ghproxy.net/`。

## 1.0.4 更新了什么

- 历史记录页新增「按博主分类」左栏：按博主汇总数量，点击只看该博主，支持全部博主/未知博主，随搜索、类型、平台等筛选联动，导出 CSV 也按当前博主筛选。

MediaDesk 从"视频归档 + 音乐 + 字幕转写"改成**纯视频下载器**：

- 彻底删除：音乐相关全部内容、安卓端、字幕 / 转写 / 文案清洗 / 音频提取
- 修复"作者主页内容加载不全"：主页列表改为流式分页加载，边翻页边显示，可一直加载到全部作品（B站已实测通过；抖音匿名只放出约 18 条，点工具栏「抖音登录」扫码后可继续翻页）
- 新增批量链接页：一行一链，逐个解析，失败单独列出
- 下载队列重做：并发 1–4、画质选择（最高/1080P/720P/480P）、实时进度与速度、失败自动重试一次、重试 / 移除 / 定位文件
- 抖音登录：工具栏「抖音登录」扫码，cookie 存本机，主页列表自动带上登录态
- 下载历史页：搜索/筛选/按博主分类/导出 CSV/重新下载；账号管理弹窗：查看登录态、退出登录、导出账号数据 CSV（不含 cookie）

## 文件

| 路径 | 说明 |
| --- | --- |
| `desktop/MediaDesk-1.0.4-win64.zip` | 桌面端当前版本，免安装 |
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
