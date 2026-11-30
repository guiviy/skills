# Ghost Downloader 3 — 全协议开源下载器（IDM 的开源替代）

## 是什么

Ghost Downloader 3（https://github.com/XiaoYouChR/Ghost-Downloader-3 ，作者 XiaoYouChR，GPL-3.0，16k+ stars）是一个跨平台的开源下载管理器，目标是「一个下载器管全部协议」：HTTP/HTTPS、磁力/BitTorrent、FTP、M3U8/HLS、MPEG-DASH、eD2k 都在一个任务列表里。Python + PySide6（Qt 6）编写，界面是 Fluent 风格。

平台覆盖是它的一大卖点：Windows 10+、macOS 13+、Linux（glibc 2.35+）、**Android 9+**（官方安卓版，能后台下载、录制 M3U8 直播）。各协议靠成熟引擎拼装：BT 用 libtorrent、流媒体用 N_m3u8DL-RE、视频站解析用 yt-dlp、FTP 用 aioftp、HTTP 层用可模拟浏览器 TLS 指纹的 wreq；功能以「功能包（Feature Pack）」插件形式扩展（bittorrent_pack、m3u8_pack、yt_dlp_pack、bili_pack 等独立更新）。

对 Agent/脚本友好的两点：内置命令行客户端 `ghd`，以及 **aria2 兼容的 RPC 接口**——第三方工具和脚本可以直接驱动它。

浏览器扩展（基于 Cat-Catch 嗅探）能把网页里的音视频资源嗅探出来一键丢给主程序，并接管浏览器下载。

## 什么时候用

- 想要一个免费开源的 IDM 替代：多线程分片、断点续传、接管浏览器下载、批量任务，它都有，还多了种子和流媒体。
- 要下 M3U8/HLS 视频或录直播、抓 B 站/YouTube 视频（选清晰度、带字幕、选片段）时，它比通用下载器顺手得多。
- **安卓上想要一个正经下载器时**——这是它与同类最大的区别：官方安卓版功能完整，不像很多桌面下载器只有第三方移植。
- 想用脚本/Agent 驱动下载时：`ghd` CLI 或 aria2 RPC 都可编排。

对比已学的 Mister Download Manager（MDM）：MDM 是 Rust 写的桌面端 IDM 替代、**没有官方安卓版**；Ghost Downloader 3 协议面更宽（BT、eD2k、HLS/DASH）、有官方安卓版和直播录制，代价是 Python/Qt 体积更大、作者因学业更新放缓。两者按平台需求选：安卓刚需选 GD3，桌面极简选 MDM。

## 怎么安装

只存技能说明，不用现在装。

- **Windows**：GitHub Releases 下 `Ghost-Downloader-v<版本>-Windows-x86_64-Setup.exe`（ARM 机型选 arm64 版）。
- **Linux**：一键脚本 `curl -fsSL https://raw.githubusercontent.com/XiaoYouChR/Ghost-Downloader-3/main/scripts/install.sh | sh`，或用 AppImage / .tar.xz（新版不再提供 .deb）。
- **macOS / Android**：Releases 里对应安装包；安卓版支持应用内增量更新。
- **浏览器扩展**：按仓库文档装扩展并与主程序配对，之后网页资源嗅探与下载接管自动生效。
- **命令行**：在设置里安装 Command Line Tool 后即可用 `ghd`。

## 核心用法

- **日常下载**：粘贴链接或拖入种子/磁力/m3u8 地址建任务；支持智能分片、限速、计划任务、下载完自动关机等。
- **视频站**：B 站、YouTube 等经 yt-dlp / bili 功能包解析，可选清晰度、字幕、播放列表与片段区间。
- **直播录制**：M3U8 直播可录制，带节奏控制、广告分片过滤、字幕时间轴校正、保留原始分片等选项（安卓版也能录）。
- **CLI 驱动**：`ghd add <链接>`（`-o/--folder` 指定目录，`--name`、`--header`、`--select` 等参数），输出是单个 JSON 对象，退出码 0 成功 / 1 失败 / 2 用法错误——脚本里可判读。`ghd add --help` 看全部参数。主程序没开时它会自己拉起后台。
- **换链不断传**：任务中途可更换 URL、请求头或代理，不丢已下进度——对付临时链接过期很好用。
- **RPC 集成**：aria2 兼容 RPC 让其他工具（如某些网盘/下载中转脚本）直接把它当下载后端。

## 注意事项

- **SSL 证书校验默认是关的**（项目文档明说）：下完要运行的程序之前，先在设置里把证书校验打开，别裸奔下可执行文件。
- 首次接管下载的确认弹窗默认也是关的，介意被自动接管就去设置里打开确认。
- 只从 GitHub 官方 Releases 下安装包，别用第三方打包版（下载器是高权限常驻软件，是投毒重灾区）。
- CPU 不支持 AVX 指令集的老机器跑不了；作者因学业更新放缓，遇到问题先查 Issues 里是否已有记录。
- 下载内容本身的版权与合规责任在使用者：它只是工具，别用它抓受版权保护且无权下载的内容。

## 相关链接

- 仓库：https://github.com/XiaoYouChR/Ghost-Downloader-3
