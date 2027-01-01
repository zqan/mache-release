# 马车 · 公开成品仓库

猫抓嗅探 + 全自研 Rust 下载内核（HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC）下载器的公开成品仓库，只存可执行成品与校验值；**源码在私有仓库 [`zqan/mache-src`](https://github.com/zqan/mache-src) 维护，不在本仓库公开。**

- 源码（私有）：GitHub <https://github.com/zqan/mache-src>
- 成品（公开）：GitHub <https://github.com/zqan/mache-release>

## 最新版本：1.2.10

> 1.2.10 于 2027-01-01 发布：自动更新只走 GitHub Releases（下载优先 ghproxy.io 代理直链、失败回退 GitHub 原始直链）；浏览器扩展下载接管补全无后缀下载地址识别，修复 GitHub `release-assets.githubusercontent.com` 等链接漏接管。

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [`mache-1.2.10.exe`](https://ghproxy.io/https://github.com/zqan/mache-release/releases/download/mache-1.2.10/mache-1.2.10.exe) | 15,887,872 B | 主程序本体（自动更新只替换它） |
| [`mache-1.2.10-portable.7z`](https://ghproxy.io/https://github.com/zqan/mache-release/releases/download/mache-1.2.10/mache-1.2.10-portable.7z) | 51,070,159 B | 完整便携包（主程序、sidecar/ffmpeg、Chrome/Firefox 扩展与说明），解压即用 |
| [`mache-1.2.10-portable.7z.sha256`](https://ghproxy.io/https://github.com/zqan/mache-release/releases/download/mache-1.2.10/mache-1.2.10-portable.7z.sha256) | 91 B | 便携包 SHA-256 校验值 |

GitHub 原始直链：

- <https://github.com/zqan/mache-release/releases/download/mache-1.2.10/mache-1.2.10.exe>
- <https://github.com/zqan/mache-release/releases/download/mache-1.2.10/mache-1.2.10-portable.7z>
- <https://github.com/zqan/mache-release/releases/download/mache-1.2.10/mache-1.2.10-portable.7z.sha256>

校验值：

- `mache-1.2.10.exe` SHA-256：`a0368f1b76c5119e2a6b828192c01d89253ecb214b2c4b0faba2c18006b9a038`
- `mache-1.2.10-portable.7z` SHA-256：`18626019e020f3a8b68fa2532f45d023ca9adb9d3a06a835fad82889b3627e9d`

仓库内 `成品/` 目录留档同一份三件产物。

## 功能概览

- 浏览器扩展（Chrome/Edge FlowPick、Firefox）嗅探页面媒体、JSON/XHR 接口、网盘直链、磁力/BT 与 blob 视频
- 所有外部入口（浏览器推送、网盘、手机投递、aria2 RPC、MCP、磁力搜索）先建待确认任务，确认前不传下载字节
- 自研 Rust 内核覆盖 HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC 离线解密，使用随包 ffmpeg 做封装与录制
- 内置 GitHub 下载加速、Cloudflare 节点优选、多源自动切换、BT 选择性下载与顺序模式
- 版本号与变更记录见私有源码仓库和发行说明
