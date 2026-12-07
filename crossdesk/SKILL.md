# CrossDesk — 轻量开源跨平台远程桌面

## 是什么

CrossDesk（https://github.com/kunkundi/crossdesk）是轻量开源的跨平台远程桌面应用，C++ 编写（基于 MiniRTC/WebRTC，Slint 界面），GPL-3.0-only。可以在桌面、浏览器、手机、终端上查看和控制电脑，另有 **DeskHub**「桌面墙」——同时查看和控制多台桌面。2023-11-20 创建，约 12,067 stars。中文项目（README 有中、英、日、俄版）。

定位是 TeamViewer / AnyDesk / RustDesk 风格的开源替代：跨 Windows/macOS/Linux 远程控制与远程协助，控制端可以是纯浏览器（不用装客户端），支持局域网直连（不依赖云端），可自托管信令服务；还支持经 MCP 让 AI Agent 操作远程电脑，以及终端客户端。

## 什么时候用

- 从另一台电脑、手机、平板、浏览器或终端远程控制自己的 Windows/macOS/Linux 电脑时。
- 同时管理多台机器（DeskHub 多设备墙、分组、分组输入、批量分发文件）时。
- 只走局域网的远程访问（Direct IP 模式，不经过互联网/云信令）时。
- 无人值守 / 无显示器的服务器远程访问时。
- 让 AI Agent（Codex / DSH）经 MCP 操作远程电脑、可实时监看、可人工接管时。
- 自托管远程桌面（自己跑信令 + TURN 服务器）时。

## 怎么安装 / 使用

**下载**：官网或 GitHub Releases 的预编译包；或直接打开 Web 客户端 web.crossdesk.cn（仅控制端，不用安装）。

**平台（README 核实）：**

| 平台 | 角色 |
| --- | --- |
| Windows 10+（x64/x86，安装版或便携版） | 控制 + 被控 |
| macOS 14.0+（Intel/Apple Silicon `.pkg`） | 控制 + 被控 |
| Linux Ubuntu 20.04+（glibc 2.31，amd64/arm64 `.deb`） | 控制 + 被控 |
| iOS/iPadOS（App Store） | 仅控制 |
| Android 8.0+（arm64 APK） | 仅控制 |
| Web（任意支持 WebRTC 的浏览器） | 仅控制 |
| 终端 CLI（npm 的 `@chunkdash/crossdesk-cli`，Node.js 22+） | 仅控制 |
| HarmonyOS PC/移动端 | 开发中 |

**按设备 ID 连接（默认模式）：**

1. 被控端装好并运行 CrossDesk，记下「本地桌面」下的 9 位 ID 和密码。
2. 控制端输入 9 位 ID 点连接（桌面、手机、Web 客户端都行）。
3. 输入被控端的连接密码。勾选「记住密码」后可从「最近连接」重连。

**局域网直连（Direct IP 模式）：**

1. 两端都切到 Direct IP 模式（按钮隐藏时在 设置 → 通用 → 网络 里开启）。
2. 控制端输入被控端的 `IP:端口`（如 `192.168.1.20:52888`；默认端口 52888）。
3. 输入被控端 6 位 ASCII 字母/数字 Direct IP 密码。不经过任何云信令；两端须在局域网/VPN 内互通。

**终端 CLI：**

```bash
npm install -g @chunkdash/crossdesk-cli@latest
crossdesk-cli doctor --json
crossdesk-cli 123456789
```

默认只读静默启动；按 `c` 启用输入、`+/-` 缩放、`Ctrl+]` 再按 `q` 退出。普通终端用 ANSI 渲染；支持的终端（如 Ghostty）可用 Kitty/Sixel 像素图形。

**自托管**：自己搭信令 + TURN 服务，在 设置 → 通用 → 自托管配置 里启用；两端须用同一套服务。

**从源码构建**：Xmake 3.1.1+，`git clone --recurse-submodules https://github.com/kunkundi/crossdesk.git`，按仓库 docs 里的分平台构建指南操作。

## 核心功能

- 跨平台控制/被控（Windows、macOS、Linux）+ Web、iOS、Android、终端，HarmonyOS 客户端开发中。
- 局域网 Direct IP（无云信令）；P2P 连接、TURN 中继、SRTP 媒体加密。
- DeskHub：多设备实时预览、分组、放大控制、分组输入、批量分发文件。
- 视频：优先 H.265（回退 H.264），可选 AV1；支持处用硬件编解码；支持的被控端最高 144 FPS 采集；可切换远程显示分辨率。
- 会话控制：切换显示器、键鼠输入、快捷键、文本剪贴板同步、双向拖拽传文件/文件夹、远程音频、隐私屏、网络状态。
- 受信设备（可选，默认关闭）：除密码外再限制只有配对过的设备身份能连。
- 无人值守：Windows 服务（锁屏/登录、开机自启、无显示器虚拟显示）、macOS 虚拟显示、Linux Xvfb/Xfce 无头会话。
- Agent/MCP：经本地 MCP 服务授权 Agent 观察/操作远程电脑（最多 8 个并发会话），实时监看、人工接管、剪贴板与文件工具。
- 终端 CLI：ANSI/Kitty/Sixel 渲染、缩放/平移、Pi 扩展，不依赖桌面 GUI。

## 注意事项

- **手机不能当被控端**：iOS/iPadOS 与 Android 只能控制，不能被控。
- **CLI 限制**：无 Direct IP、音频、文件传输、剪贴板同步；连不上开了受信设备限制的被控端；要求信令服务支持临时的 `cli` 身份。
- **受信设备限制**与旧客户端、终端 CLI、MCP 不兼容。
- **Linux 改分辨率**需要 X11 采集 + RandR；Wayland/XWayland 下改分辨率目前不支持。
- **HarmonyOS 客户端、MCP、终端 CLI** 标注为开发中；部分开发版功能可能不在已发布包里——以 release notes 为准。
- **Windows 无人值守自启**只在已安装的 Release 构建里有（便携版/Debug 构建没有）。
- **身份迁移**：只凭 ID/密码恢复不了已绑定的桌面身份——重装、清应用数据、换电脑前先备份身份。
- macOS 首次启动要授权「屏幕录制」与「辅助功能」。
- iOS 剪贴板单次传输上限 128 KiB。
- 默认云信令是项目自己的服务，除非自托管（自托管要自己跑信令 + TURN 服务器）。

## 相关链接

- 仓库：https://github.com/kunkundi/crossdesk
- 官网：https://www.crossdesk.cn
- Web 客户端：https://web.crossdesk.cn
- Releases：https://github.com/kunkundi/crossdesk/releases
- 用户指南、FAQ、自托管与构建指南：仓库 README 链接的 docs/
- npm CLI 包：https://www.npmjs.com/package/@chunkdash/crossdesk-cli
- 许可证：GPL-3.0-only；隐私政策见仓库 PRIVACY.md
