# 马车 · 公开成品仓库

猫抓嗅探 + 全自研 Rust 下载内核（HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC）下载器的公开成品仓库，只存可执行成品与校验值；**源码在私有仓库 [`zqan/mache-src`](https://github.com/zqan/mache-src) 维护，不在本仓库公开。**

- 源码（私有）：GitHub <https://github.com/zqan/mache-src>
- 成品（公开）：GitHub <https://github.com/zqan/mache-release> ｜ Gitee 版本清单 <https://gitee.com/zqan/mache/raw/master/update.json>

## 最新版本：1.2.9

> 1.2.9 于 2026-12-30 覆盖更新（版本号不变）：自动更新主通道改为 GitHub Releases，Gitee 仅保留 `update.json` 做版本对比与 ghproxy 代理直链。

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [`mache-1.2.9.exe`](https://github.com/zqan/mache-release/releases/download/mache-1.2.9/mache-1.2.9.exe) | 15,908,352 B | 主程序本体（自动更新只替换它） |
| [`mache-1.2.9-portable.7z`](https://github.com/zqan/mache-release/releases/download/mache-1.2.9/mache-1.2.9-portable.7z) | 51,080,374 B | 完整便携包（主程序、sidecar/ffmpeg、Chrome/Firefox 扩展与说明），解压即用 |
| [`mache-1.2.9-portable.7z.sha256`](https://github.com/zqan/mache-release/releases/download/mache-1.2.9/mache-1.2.9-portable.7z.sha256) | 89 B | 便携包 SHA-256 校验值 |

校验值：

- `mache-1.2.9.exe` SHA-256：`A1A41C149325D7DCF2336B3E02CB40EF10F3A7492BB55013DD8E174759F69F2C`
- `mache-1.2.9-portable.7z` SHA-256：`333e146a2fc41a6028dc4c75f312639420b954df85655c71de7b91d48911be13`

仓库内 `成品/` 目录留档同一份三件产物。

## 功能概览

- 浏览器扩展（Chrome/Edge FlowPick、Firefox）嗅探页面媒体、JSON/XHR 接口、网盘直链、磁力/BT 与 blob 视频
- 所有外部入口（浏览器推送、网盘、手机投递、aria2 RPC、MCP、磁力搜索）先建待确认任务，确认前不传下载字节
- 自研 Rust 内核覆盖 HTTP / BT / 磁力 / HLS / DASH / FTP / FTPS / 直播录制 / DRM-CENC 离线解密，使用随包 ffmpeg 做封装与录制
- 内置 GitHub 下载加速、Cloudflare 节点优选、多源自动切换、BT 选择性下载与顺序模式
- 版本号与变更记录见私有源码仓库和发行说明