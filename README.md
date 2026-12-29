# 马车 · 公开成品仓库

猫抓嗅探 + 全自研 Rust 下载内核（HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC）下载器的公开成品仓库，只存可执行成品与校验值；**源码在私有仓库 [`zqan/mache-src`](https://github.com/zqan/mache-src) 维护，不在本仓库公开。**

- 源码（私有）：GitHub <https://github.com/zqan/mache-src>
- 成品（公开）：GitHub <https://github.com/zqan/mache-release> ｜ Gitee <https://gitee.com/zqan/mache>

## 最新版本：1.2.8

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [`mache-1.2.8.exe`](https://github.com/zqan/mache-release/releases/download/mache-1.2.8/mache-1.2.8.exe) | 15,778,816 B | 主程序本体（自动更新只替换它） |
| [`mache-1.2.8-portable.7z`](https://github.com/zqan/mache-release/releases/download/mache-1.2.8/mache-1.2.8-portable.7z) | 51,039,049 B | 完整便携包（主程序、sidecar/ffmpeg、Chrome/Firefox 扩展与说明），解压即用 |
| [`mache-1.2.8-portable.7z.sha256`](https://github.com/zqan/mache-release/releases/download/mache-1.2.8/mache-1.2.8-portable.7z.sha256) | 91 B | 便携包 SHA-256 校验值 |

校验值：

- `mache-1.2.8.exe` SHA-256：`E13B853E1D57742A73E7BCDA8511CC525C3253BCE3A88E56D79049A61D84F51D`
- `mache-1.2.8-portable.7z` SHA-256：`8d405f3c56418c9966c281aaa08bcb107ce8c928af48930a9bf26d6fc4523244`

仓库内 `成品/` 目录留档同一份三件产物。

## 功能概览

- 浏览器扩展（Chrome/Edge FlowPick、Firefox）嗅探页面媒体、JSON/XHR 接口、网盘直链、磁力/BT 与 blob 视频
- 所有外部入口（浏览器推送、网盘、手机投递、aria2 RPC、MCP、磁力搜索）先建待确认任务，确认前不传下载字节
- 自研 Rust 内核覆盖 HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC 离线解密，使用随包 ffmpeg 做封装与录制
- 内置 GitHub 下载加速、Cloudflare 节点优选、多源自动切换、BT 选择性下载与顺序模式
- 版本号与变更记录见私有源码仓库和发行说明