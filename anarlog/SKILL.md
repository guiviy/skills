# anarlog 本地优先 AI 会议记事本

一句话：开源、本地优先的 AI 会议记事本（Granola 的开源替代）——不派 bot 进会，直接听设备音频、可在本机转写，笔记存在本地 SQLite，可自带 API Key（BYOK）。

官方仓库：https://github.com/fastrepl/anarlog
官方文档：https://docs.anarlog.so（README 链接）
许可：社区版 MIT（GitHub 标注 MIT License，README License 段：Community application 为 MIT）；`enterprise/` 企业组件为商业许可（source-visible），完整边界见仓库 `LICENSING.md`。2026-12-28 核查。原名 Hyprnote，后短暂叫 char，现名 anarlog（README Name history）。

## 什么时候用

- 开会想要 AI 转写+摘要，但不想让 bot 出现在参会者列表、不想把会议默认存到厂商云：它在设备上采音频，笔记与转写在本地 SQLite、录音是本地文件，可随时导出 Markdown。
- 想自己选 AI：转写与摘要/聊天是两个独立环节，可分别换——本机模型、本地服务器（如 Ollama、LM Studio）、自带 API Key，或可选的 Anarlog Cloud（美国运行）。
- 想让 agent 读自己的会议：自带 CLI + 本地 MCP server，读桌面端本地数据库搜/读会议，无需云账号。
- 不适合：需要 bot 代替你出席你不参加的会（README 对比表称 Otter Notetaker 可做到，anarlog 不能）；需要 SOC 2 / ISO 27001 / HIPAA 合规背书的场景——README 明说 anarlog 不声称这些，可选云在美国。

## 里面有什么 / 核心功能

- 无 bot 采音：直接捕获设备音频，参会者列表里什么都不出现。
- 本地转写：支持的 Apple Silicon Mac 上可实时本机转写（Soniqo、Apple Speech）；内置 Whisper 模型在 Apple Silicon、Windows、Linux 上本机批量转写（x86-64 需 CPU 支持 AVX2、FMA、F16C、BMI2）；Intel Mac 用本地转写服务器或自选 provider。
- AI 分工（README How AI works）：音频→转写在 **AI → Transcription** 设；转写+memo→摘要/标题/聊天在 **AI → Summaries and chat** 设；所选 provider 与模型在 **Settings → Voice** / **Settings → Intelligence** 可见。云端托管路线细节（转写/摘要各用什么模型）以 README 该表与官方文档 Models and providers 页为准，会变，不要凭记忆写死。
- 云可选：本地录音与笔记不需账号；托管 AI、加密 CloudSync、分享是 Anarlog Pro 功能。Pro 的 CloudSync 默认开、加密设置完成后开始同步，可在 **Settings → Sync** 关。分享的发送范围（标题/时间/参会者/摘要，录音需单独开 Share audio；文件夹分享发指令与全部笔记摘要或正文、不含录音）见 README What runs where 表与官方 Sharing 文档。
- CLI 与 MCP：`anarlog` 命令一身二任（CLI + 本地 MCP server），stdio 接入配置形如 `{"mcpServers":{"anarlog":{"command":"anarlog","args":["mcp"]}}}`；本地 server 不开端口、不把会议数据发给 Anarlog 服务器。
- 2.0 原生重构：以 Rust + GPUI 替代 Tauri/WebView 外壳，笔记仍在同一本地 SQLite；README 给了 macOS 上与 1.4.35 的冷启动/空闲内存对比数字（项目方自测，当参考）。
- 仓库含 `apps/desktop`、`apps/cli`、`apps/mobile`（iOS/Android 源码）、`crates/*`（采音/转写/说话人分离/存储等 Rust 库）、`skills/anarlog`（CLI 与 MCP 的 agent 技能）、`enterprise/`（商业许可）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

| 平台 | 方式 | 状态 |
| --- | --- | --- |
| macOS 15+（Apple Silicon 或 Intel） | `brew install --cask anarlog`，或 anarlog.so/download 的 DMG | 正式 |
| Windows 10/11 x64 | WinGet（先装 VC++ 运行时 `Microsoft.VCRedist.2015+.x64`，再 `winget install --id XPDLN196NKSW10 --source msstore`），或下载页安装器/Microsoft Store | Beta |
| Debian 13 / Ubuntu 24.04+（x64/ARM64） | 签名 APT 仓库（命令见 README APT 段，含加 keyring 与 sources），或下载页 `.deb` | Beta |
| Arch Linux（x64/ARM64） | 仓库 `packaging/aur/anarlog-bin/PKGBUILD` 用 `makepkg -si` 构建 | Beta |
| 其他 Linux（glibc 2.39+，x64/ARM64） | Homebrew `brew install --cask anarlog`（装 AppImage 并加入应用菜单），或下载页 AppImage | Beta |

每个 Release 附各构建的 SHA-256 校验和（GitHub Releases）。旧版 Debian/Ubuntu 能装包但启动不了（README 明示）。

CLI/MCP：在直下载版桌面端 **Settings → Integrations**（Advanced 下的 CLI & MCP）里装；Mac App Store 版不含 CLI，需从源码 `cargo install --locked --path apps/cli` 构建。

源码开发需 Node.js 22+、pnpm 11.1.1、Rust 工具链、process-compose 1.122.0+ 等（README Local development），细节查 `CONTRIBUTING.md`。

以上只记录：brew/winget/apt/makepkg/cargo 装包、填自带 API Key、开 Pro/CloudSync 都须用户确认后才做，不自行执行、不代填 Key、不订阅付费。

## 核心用法

1. 装好后按官方文档 record your first meeting 录第一场会；本地录音与笔记无需账号。
2. 选转写方式（**AI → Transcription**）：本机实时/Whisper 批量/本地服务器/自带 Key/云端托管，按平台条件选（见上）。
3. 选摘要与聊天模型（**AI → Summaries and chat**）：本地模型、自带 API、OpenAI 兼容本地服务器（如 Ollama、LM Studio），或可选 Anarlog Cloud；注意 README 提醒：已登录的聊天若用 web search，搜索查询会发到 Anarlog 托管服务。
4. 笔记在本地 SQLite，随时导出 Markdown；要同步/分享先想清 Pro 与 CloudSync 默认开的设置（**Settings → Sync** 可关）。
5. 给 agent 用：装 CLI 后把上面的 MCP 配置加进 MCP 客户端，agent 即可搜/读本地会议；CLI 具体子命令查官方文档 CLI installation / MCP for agents，README 未列全，不要编造。

## 注意事项 / 限制

- Windows 与 Linux 版均为 Beta；实时本机转写只在支持的 Apple Silicon Mac 上，Whisper 是批量不是实时，x86-64 有 CPU 指令集门槛。
- 隐私边界要分清：本地模式数据不出设备；一旦用 Anarlog Cloud/Pro，托管 AI 与 CloudSync 在美国运行且 Pro 同步默认开；自带 Key 则数据发给所选 provider。用前逐项确认当前设置（Settings → Voice / Intelligence / Sync）。
- 许可分界：社区版 MIT 可 fork/审计/自建；`enterprise/` 是商业许可，别把整个仓库都当 MIT 用。
- 无 SOC 2 / ISO 27001 / HIPAA（README 自述）；合规场景不要拿它替代有背书的厂商。
- 录音同意与会议录制法规由使用者负责，工具无 bot 不等于可不告知参会者——按所在地区与公司政策办。
