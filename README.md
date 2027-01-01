# 马车 · 公开成品仓库

猫抓嗅探 + 全自研 Rust 下载内核（HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC）下载器的公开成品仓库，只存可执行成品与校验值；**源码在私有仓库 [`zqan/mache-src`](https://github.com/zqan/mache-src) 维护，不在本仓库公开。**

- 源码（私有）：GitHub <https://github.com/zqan/mache-src>
- 成品（公开）：GitHub <https://github.com/zqan/mache-release>

## 最新版本：1.2.11

> 1.2.11 于 2027-01-01 发布：文件类型列表外的文件类型不再拦截，未知扩展名仍可正常下载并自动落到兜底分类「其他」；带明确文件后缀的 JSON/XML 等数据响应不再被当成网页/接口拦截，继续拦截 HTML 登录页/错误页与 404/410。

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [`mache-1.2.11.exe`](https://ghproxy.io/https://github.com/zqan/mache-release/releases/download/mache-1.2.11/mache-1.2.11.exe) | 15,892,992 B | 主程序本体（自动更新只替换它） |
| [`mache-1.2.11-portable.7z`](https://ghproxy.io/https://github.com/zqan/mache-release/releases/download/mache-1.2.11/mache-1.2.11-portable.7z) | 51,072,682 B | 完整便携包（主程序、sidecar/ffmpeg、Chrome/Firefox 扩展与说明），解压即用 |
| [`mache-1.2.11-portable.7z.sha256`](https://ghproxy.io/https://github.com/zqan/mache-release/releases/download/mache-1.2.11/mache-1.2.11-portable.7z.sha256) | 91 B | 便携包 SHA-256 校验值 |

GitHub 原始直链：

- <https://github.com/zqan/mache-release/releases/download/mache-1.2.11/mache-1.2.11.exe>
- <https://github.com/zqan/mache-release/releases/download/mache-1.2.11/mache-1.2.11-portable.7z>
- <https://github.com/zqan/mache-release/releases/download/mache-1.2.11/mache-1.2.11-portable.7z.sha256>

校验值：

- `mache-1.2.11.exe` SHA-256：`7c268f9f53abf5f68f5c297ab394507d2617ea23394358bfe527a088bad5e084`
- `mache-1.2.11-portable.7z` SHA-256：`5f3942da4032fbe830ddb4f92879162af2f8de7951e7ef12c4ae5ec10835be59`

仓库内 `成品/` 目录留档同一份三件产物。

## 功能概览

- 浏览器扩展（Chrome/Edge FlowPick、Firefox）嗅探页面媒体、JSON/XHR 接口、网盘直链、磁力/BT 与 blob 视频
- 所有外部入口（浏览器推送、网盘、手机投递、aria2 RPC、MCP、磁力搜索）先建待确认任务，确认前不传下载字节
- 自研 Rust 内核覆盖 HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC 离线解密，使用随包 ffmpeg 做封装与录制
- 内置 GitHub 下载加速、Cloudflare 节点优选、多源自动切换、BT 选择性下载与顺序模式
- 版本号与变更记录见私有源码仓库和发行说明
