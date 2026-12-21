# Hermes Agent（Nous Research 自我进化智能体）

一句话：Nous Research 的自托管 AI 智能体，"The agent that grows with you"——有持久记忆、会把复杂任务沉淀成可复用技能，跑在自己电脑或服务器上，手机上也能接着聊。

官方仓库：https://github.com/NousResearch/hermes-agent
官网/文档：https://hermesagent.com ；文档 https://hermesagent.com/docs
许可：MIT（README License 一节明示 "MIT — see LICENSE"；GitHub 元数据识别为 Other/NOASSERTION，以仓库 LICENSE 与 README 为准）。Fork/再分发须用自己的 Google Cloud OAuth client，不得复用 Nous Research 的 Client ID，且自有 client 未经 Google 批准拿不到 Connect with Gemini（README）。

## 什么时候用

- 想自托管一个长期陪跑的个人智能体：记得偏好、能搜历史对话、把做过的复杂任务变成技能并在使用中自我改进。
- 想从 Telegram、Discord、Slack、WhatsApp、Signal 或 CLI 多入口用同一个智能体，跨平台续聊。
- 想自由换模型：Nous Portal、OpenRouter、OpenAI、自有端点等，`hermes model` 切换、不改代码、不锁定（README）。
- 需要内置 cron 定时自动化、子智能体并行委派，或把执行环境放在 Docker/SSH/Modal/Daytona/Vercel Sandbox 等后端。
- 不适合：不想给智能体终端/工具权限、也不愿维护一台常开机器或 VPS 的场景；或只想用现成 SaaS 聊天。

## 功能要点（README）

- 真终端界面：完整 TUI，多行编辑、斜杠命令自动补全、对话历史、打断改向、工具输出流式显示。
- 闭环学习：智能体维护的记忆带周期提醒；复杂任务后自主建技能，技能在使用中自改进；FTS5 会话搜索 + LLM 摘要做跨会话召回；Honcho 辩证用户建模；兼容 agentskills.io 开放标准。
- 消息网关：Telegram、Discord、Slack、WhatsApp、Signal 与 CLI 同一个 gateway 进程；语音备忘转写、跨平台对话连续。
- 定时自动化：内置 cron 调度器，自然语言定日报、夜间备份、周审计等无人值守任务，可投递到各平台。
- 委派并行：派生隔离子智能体并行工作；可写 Python 脚本经 RPC 调工具，把多步流水线压成零上下文成本的轮次。
- 终端后端：内置 local、Docker、SSH、Modal、Daytona、Vercel Sandbox 六种，另有 Singularity/Apptainer 等插件后端；Daytona/Modal 提供 serverless 持久化，闲置休眠、按需唤醒。README 称可跑在 $5 VPS 或 GPU 集群上。
- 研究用途：批量轨迹生成、轨迹压缩，用于训练下一代工具调用模型。
- 迁移：可从 OpenClaw、Claude Code、Codex CLI、Cursor 导入设置、记忆与技能（OpenClaw 的 API Key 需明确要求才带）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

三种形态：Hermes Desktop（macOS/Windows/Linux 应用，hermesagent.com 下载）、Hermes CLI（终端/脚本/SSH）、Hermes Mobile（iPhone/Android 应用）。

CLI，Linux / macOS / WSL2：
```sh
curl -fsSL https://hermesagent.com/install.sh | bash
```
⚠️ `curl | bash` 形式，执行前须用户明确确认。

CLI，Windows 原生（PowerShell，无需 WSL）：
```powershell
iex (irm https://hermesagent.com/install.ps1)
```
⚠️ 远程脚本直接执行形式，执行前须用户明确确认。README 称源码安装器把 Python 3.14、Node.js、npm、pnpm、ripgrep、FFmpeg 与 Python 依赖交给 PM 管理；无 Git 时暂存经验证的 Git for Windows 包，不替换系统 Git。另有 MSIX/App Installer 包，见 README 链接的安装方式页。原生 Windows 装在 `%LOCALAPPDATA%\hermes`，WSL2/Linux 装在 `~/.hermes`。

Android / Termux：有签名 APT 仓库（aarch64，`stable` 与 `canary` 两个 channel，含 Python、Node.js 与 TUI），按 README 链接的 Termux 指南装，不要用桌面/服务器安装脚本。

装完后：
```sh
source ~/.bashrc    # 或 source ~/.zshrc，刷新 shell
hermes              # 开始聊天
```

## 核心用法

```sh
hermes              # 交互式 CLI，开始对话
hermes model        # 选 LLM 提供商与模型
hermes tools        # 配置启用哪些工具
hermes config set   # 设置单个配置值
hermes config get   # 查看单个配置值
hermes gateway      # 启动消息网关（Telegram、Discord 等）
hermes setup        # 完整设置向导（一次配完）
hermes update       # 更新到最新版
hermes doctor       # 诊断问题
```

- 不想逐个收集 API Key：`hermes setup --portal` 走 Nous Portal 订阅（OAuth 登录），一个订阅覆盖 300+ 模型与 Tool Gateway（网页搜索、FAL 图像生成、OpenAI TTS、Browser Use 云浏览器）；`hermes portal info` 查看接通情况。也可以继续逐工具自带 Key，网关按后端分别开关（README）。订阅价格 README 未给出，查 portal.nousresearch.com，不要编造。
- 消息平台入口：先 `hermes gateway setup` 再 `hermes gateway start`；CLI 与消息端共享多数斜杠命令，如 `/new`、`/model [provider:model]`、`/personality [name]`、`/retry`、`/undo`、`/compress`、`/usage`、`/skills` 或 `/<skill-name>`、`/stop`（消息端中断）。
- 从别的智能体迁移：`hermes setup` 时会询问并预选发现的 `~/.openclaw`、`~/.claude`、`~/.codex`、`~/.cursor`；装完后也可 `hermes plugins install agent-importers` 后用 `hermes import-agent openclaw`（`--dry-run` 预览、`--migrate-secrets` 才带白名单内 API Key），或 `claude-code` / `codex` / `cursor`。旧拼写 `hermes claw migrate` 仍可用。
- 完整命令与配置查 https://hermesagent.com/docs（CLI Usage、Configuration、Messaging Gateway、Security、Tools & Toolsets、Skills System、Memory、MCP Integration、Cron Scheduling 等章节）。

## 注意事项/限制

- 这是能跑终端命令、用工具的智能体：命令审批、DM 配对、容器隔离等安全设置见文档 Security 章节；给权限前先想清它能碰什么，重要账号/支付不要经它操作。
- 模型与工具要么自带 Key 按量付费，要么订阅 Nous Portal；README 未给出价格与额度，启用付费项前先核成本，不要编造。
- 安装是 `curl | bash` / `iex (irm ...)` 远程脚本形式，执行前须用户明确确认；本技能只记录，不执行、不填 Key、不注册。
- Windows 杀毒软件可能把其 `bin` 目录下的 `uv.exe` 误报为恶意软件，README 称是误报并给了 attestation 校验与加白名单（白名单加文件夹而非文件哈希）的方法，照 README Troubleshooting 一节操作。
- README 未给出配置文件完整格式、网关端口、各平台机器人创建步骤——要用时查 hermesagent.com/docs，不要编造。
