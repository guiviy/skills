# Gemini API CLI（gemini-api）：给现有 Agent 接 Gemini 多模态能力

一句话：Google 官方开源（Apache-2.0，仓库自述 experimental、README 标注 beta）的单二进制 Go CLI，让有 shell 的 Agent（Claude Code、Codex、Antigravity、Cursor、OpenClaw、Hermes 等）通过命令行调用 Gemini API：文本生成、生图、TTS、音乐、视频、文档/媒体分析、转写、后台托管 Agent（Deep Research 等）。它本身不是编码 Agent，也不是 Gemini CLI 的替代品——是被别的 Agent 调用的工具。

官方仓库：https://github.com/google-gemini/gemini-api-cli
API Key 入口：https://aistudio.google.com/api-keys

## 什么时候用

- 做项目时顺手出素材：UI 配图/图标/海报直接落盘到项目目录（`--out ./assets/`），Agent 拿返回路径继续引用。
- 旁白配音（单/多角色）、BGM、演示视频、Hero 背景视频。
- 硬啃大文档与媒体：PDF、图片、音频、视频、CSV、YouTube 链接问答分析；音视频转写成 md/text/json/srt 字幕。
- 后台长任务：`agent run --background` 拉起托管 Agent（如 Deep Research）做竞品调研，保存 interaction ID 之后轮询取结果，不阻塞主线写代码。
- 判断类问题：`decide` 对文本/媒体做 yes/no、多选、评分，返回校准概率。

## 安装与鉴权（仅记录，需用户确认后才装、才填 Key）

四条官方路线：macOS/Linux 安装脚本、Windows PowerShell 安装脚本、`go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@latest`（当前 main 需 Go 1.26.10+）、GitHub Releases 预编译包放 PATH。安装脚本是 curl|bash / iwr|iex 形式——按本机规矩不照跑，要装先读脚本或用预编译包/Go install，并经用户确认。

鉴权：`gemini-api auth login` 把 Key 存系统钥匙串（macOS Keychain / Linux Secret Service / Windows Credential Manager，兜底 `~/.config/gemini-api/config.yaml`）；或环境变量 `GEMINI_API_KEY`。`gemini-api whoami` 查当前配置与凭证来源。Key 只进钥匙串/环境变量，不写进代码、聊天或记忆。

给 Agent 接入：二进制内嵌 `gemini-api-cli` 技能，`gemini-api install-skill` 交互选 Agent 与位置（项目内或 `--global`），脚本场景用 `--agent claude-code,codex` 等标志、先 `--dry-run` 预览。不支持技能的 Agent 可在 AGENTS.md/CLAUDE.md 等指令文件里加一段调用规范（查 --help/--usage 选命令、--schema 看请求体、先 --dry-run 预览、捕获返回路径与 interaction ID）。

## 核心命令（默认模型以 2026-12-19 README 为准，beta 期会变）

| 类别 | 命令 | 用途 / 默认模型 |
|---|---|---|
| Create | `generate` | 文本与多模态生成（gemini-4-neon） |
| Create | `image` | 生图/编辑/分解/放大（gemini-nano-banana-3），支持 --mask、--background、--image-size 1K..8K、--aspect-ratio |
| Create | `tts` | 语音合成（gemini-3.8-flash-tts），--voice/--style/--multi-speaker |
| Create | `music` | 音乐生成（lyria-4） |
| Create | `video` | 视频生成与编辑（gemini-omni-1.2-flash），--async 异步 |
| Understand | `analyze` | PDF/图/音频/视频/CSV/YouTube 问答（gemini-4-neon），-i 可重复 |
| Understand | `decide` | yes/no、多选、评分 + 校准概率（gemini-decision-2） |
| Understand | `transcribe` | 转写 md/text/json/srt（gemini-transcribe-1） |
| Manage | `agent` | run/status/cancel + 托管 Agent 定义增删查 |
| Manage | `files` | Files API 上传/列/删（48 小时保留） |
| Manage | `models` / `voices` | 离线模型目录与在线查询 / 自定义音色增删查 |
| Manage | `configure` / `auth` / `whoami` / `install-skill` | 配置、鉴权、查状态、装内嵌技能 |
| Advanced | `environments` / `credentials` / `webhooks` / `triggers` | 沙盒环境、服务端凭证、webhook、cron 触发托管 Agent |
| Utility | `explore` / `version` | 交互式命令浏览器 / 版本 |

## Agent 友好的关键设计

- 自描述：`--help`、`--usage`（机器可读 KDL 全命令树）、`--schema`（请求体 JSON Schema）全内置，Agent 现场查不用背文档。
- `--dry-run` 离线校验并打印将要发出的 HTTP 请求（凭证脱敏），不联网、不读钥匙串——花钱调用前先预演。
- 输出可编程：媒体命令只往 stdout 打印落盘路径；`--output-format json|toon`、`--jq` 内联过滤；流式命令要离散 JSON 需 `--stream=false`。
- 无状态：每次调用独立；多轮靠 `previous_interaction_id`，大文件（约 >14MB 原始 / 20MB base64）先 `files upload --wait` 拿 `files/<id>` URI 复用。
- `--body @file.json` 直达 Interactions API 全量请求体（如 image 的 response_format、store:false 关服务端存储），配合 --schema→--body→--dry-run 三步走。
- 退出码分层：0 成功、1 运行/API 失败、2 用法错误、3 鉴权失败；`--agent-mode` 出结构化 JSON 错误信封。

## 费用与限制（帖子夸大点，逐条核实）

- 工具免费开源 ≠ 调用免费：免费层 Key 只能指定 `-m gemini-4-hydrogen` 做文本与文档分析；默认模型 gemini-4-neon 及生图、视频、音乐命令都要付费 API Key（绑账单）。帖子「零成本白嫖」只覆盖文本/文档这一小块。
- 帖子称 Lyria 3.5，README 现行默认已是 lyria-4；「免版权原创配乐」README 无此承诺，商用授权以 Gemini API 条款为准，别按帖子口径对外保证。
- 帖子称 5300+ Star，第三方镜像 2026-12-18 数据为 5,140 Star——量级对、数字略夸。
- beta/experimental：版本间可有破坏性变更，自动化/CI 里钉死 release 版本；官方不接受外部 PR，修复等官方发版。
- 透明底图标靠 image 的 --background transparent / response_format background 字段，是模型生成结果、不是抠图保证，交付前验图。
- 本技能仅学存档：未安装、未注册、未填 Key。真要用需用户确认安装路线并提供/授权 Gemini API Key，且媒体生成是付费调用，先报成本再跑。
