# Decepticon — 自主红队 Agent

Decepticon 是开源的自主红队（Red Team）Agent，按真实攻击链执行侦察、利用、提权、横向移动与 C2，而非只跑扫描器出报告。

官方仓库：https://github.com/BitterSecurity/Decepticon
官网：https://decepticon.red ，文档：https://docs.decepticon.red

## 授权边界（必须先读）

- **仅限自有系统，或已取得系统所有者明确书面授权的目标。禁止对未授权目标使用。**
- README 免责声明原文要点：未经系统所有者明确书面授权，不得对任何系统或网络使用本项目；未授权访问计算机系统违法，使用者自负责任。
- 每次 Red 行动都从操作员批准的目标与 RoE（交战规则）开始；`/new` 只是同行动内开新会话，不改变目标授权。
- 没有书面授权时，不要安装、不要启动、不要把任何第三方站点/IP 填为目标。

## 什么时候用

- 已有授权的红队演练、渗透测试，需要多 Agent 按杀伤链分工推进时（README 称 16 个专家 Agent：编排、侦察、利用、后渗透、漏洞研究，以及 AD、云、智能合约、逆向、分析等领域专家）。
- 需要交互式 shell 工具（`msfconsole`、`sliver-client`、`evil-winrm` 等）在持久 tmux 会话里被 Agent 驱动时。
- 也可作库/SDK 集成，或经 MCP 接入 Claude Code / Codex；另有 Blue 模式做防御调查（`/mode blue`）。
- 项目状态：官方正在把 Decepticon 全部移植到 Rust，并开发 Windows/Linux/macOS 桌面应用；自托管 Web 工作区（终端、浏览器、Ghidra、BloodHound）为即将发布的免费 Docker 镜像。

## 安装方式（仅记录，需用户确认后才装）

前置：Docker 与 Docker Compose v2。支持 macOS（Apple Silicon + Intel）、Linux（amd64 + arm64）、Windows（amd64 + arm64，原生 PowerShell 或 WSL2）。

macOS / Linux / WSL2：

```bash
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # 交互向导：provider、API key、模型 profile
decepticon           # 启动核心栈并进入终端 CLI
```

Windows（PowerShell 原生）：

```powershell
irm https://decepticon.red/install.ps1 | iex
decepticon onboard
decepticon
```

默认启动本地核心服务（LiteLLM、PostgreSQL、Neo4j、Skillogy、LangGraph、sandbox）；BloodHound CE、Sliver C2、REA/Ghidra 等专家负载按需启动。命令在 Kali Linux 沙箱、独立 `sandbox-net` 网络中运行，与管理面 `decepticon-net` 分离。

作库安装（仍需上述运行时服务，或把 URL 指向自有等价服务）：

```bash
pip install decepticon
pip install "decepticon[neo4j]"
```

## 核心用法

交互 CLI 内按 `/` 浏览命令：

| 命令 | 用途 |
|---|---|
| `/help`、`/shortcuts` | 查看命令/快捷键 |
| `/model`、`/status` | 选模型/看会话连接 |
| `/plan` | 进入可选 Plan 模式再发规划消息 |
| `/mode red`、`/mode blue` | 切红队/蓝队调查 |
| `/new` | 同行动同模式开新会话（空闲时） |
| `/sessions`、`/resume` | 浏览已存会话/继续暂停工作 |
| `/quit`、`/exit` | 离开聊天（服务继续运行） |

接入编码 Agent（启动 Decepticon 后注册其 MCP server，再跑 `decepticon skill install`）：

```bash
claude mcp add --scope user decepticon -- decepticon mcp serve
codex mcp add decepticon -- decepticon mcp serve
```

模型 profile：`eco`（默认，分层）、`max`（全 HIGH）、`test`（全 LOW）；经 `decepticon onboard` 配置 provider 与凭据回退链。README 列出的 provider 包括 Anthropic、OpenAI、Google Gemini、DeepSeek、OpenRouter、Ollama（本地）等。

## 注意事项 / 限制

- 再次强调授权边界：仅限自有或书面授权目标，禁止未授权使用；这也是本技能的使用前提。
- 需要 Docker 环境与模型 provider 凭据（或本地 Ollama）；API key 等凭据只经 onboard 向导配置，不写进聊天或文件。
- README 的 XBOW 基准（102/104）是官方自报成绩，引用时注明来源，不要当独立验证结论。
- 许可证 Apache-2.0。
