# OpenHack 本地 AI 安全扫描/渗透测试

一句话：本地运行的 AI 安全扫描器——接上自己的 AI provider 后，选一个项目做源码扫描、或选一个目标做渗透测试，在浏览器仪表盘或终端里看带证据和 PoC 的 findings。

官方仓库：https://github.com/openhackai/OpenHack
许可：AGPL-3.0-only（© 2026 OpenHack，README License 段与 GitHub 页面标注一致，2026-12-28 核查）；v2.0.0 及更早的 MIT 版本保留 MIT 条款，第三方组件各有许可（见仓库 THIRD_PARTY_NOTICES.md）。AGPL 含分发与网络使用的源码共享义务，商用/二次分发前先读 LICENSE 全文。

## 授权边界（必须遵守）

- **渗透测试仅限自有系统或已取得书面授权的目标**，无授权不得对任何第三方系统运行 pentest 或 PoC。README 原文同样强调：Only test systems you are authorized to test；每次 engagement 记录授权人，目标或范围变更时仪表盘会再次确认。
- 源码扫描同样只扫自己有权审查的代码；扫描会把源码摘录发给所接的 AI provider，涉密/第三方代码先确认外发许可。
- 本技能只做知识记录：安装、接 provider 填 Key、跑扫描/渗透都须用户本人确认后才进行，不自行执行。

## 什么时候用

- 给自己的代码库做 AI 辅助安全审查：映射代码库、分焦点多轮审查、质疑每个候选 finding、按证据判定，确认的 finding 附可自己运行的 PoC。
- 对自己有权测试的运行中 Web 应用做渗透测试：Docker 沙箱里从外部攻击、独立 agent 复现每个 finding、写并运行 PoC。
- 不想把代码/结果托管到云端扫描服务：无账号可用，扫描、findings、设置都留在本机（但审查所需的源码摘录/请求会发给所接 AI provider）。
- 不适合：无授权目标（见上）；完全离线扫描（provider 调用需要联网）；原生 Windows（暂无，须在 WSL 2 里装跑）。

## 里面有什么/核心功能

- **Source scans**：代码库映射 → 分焦点审查 → 候选 finding 质疑 → 证据判定；确认项带 PoC。代码只读不执行不修改，源码 finding 是 AI 审查结论、不等于运行时漏洞证明，OpenHack 不替你跑源码 PoC。
- **Pentests**：Docker 沙箱（Docker Desktop/OrbStack/Colima，OpenHack 可启动已装的但不替你装 Docker；首次渗透前下载所需三个镜像）；沙箱唯一出口是只放行范围内主机的代理；每个请求带 `X-OpenHack-Engagement: <pentest ID>` 流量标记；运行按时间或花费上限停（花费上限默认 $50，价格未知的模型只用时间上限）。
- **仪表盘**（默认 http://127.0.0.1:6969，仅监听 loopback）：Assistant 问答与启停扫描（渗透动作需批准，API Key 不经聊天）、Projects、Scans（实时活动/覆盖/预估花费/停与续）、Findings（证据/PoC/修复建议/状态，可 Copy for agent 交给 coding agent）、Pentests（engagement/实时运行/路由与 findings 图）、Settings（凭据/模型/推理强度/workers/花费上限等）。OpenHack Pro（企业版业务影响评估、自动修复、Slack 集成）不在本地扫描器内。
- **Providers**：OpenAI、Anthropic、Morph、OpenRouter、OrcaRouter、Google Gemini、Perplexity Orchestrator、Cerebras、OpenCode、Silk Compute/Together AI/Fireworks AI/Groq/DeepSeek/Mistral AI/xAI/AI/ML API、自定义 OpenAI 兼容端点（LiteLLM、vLLM、Ollama、LM Studio 等，模型须支持 tool calling）均可做代码扫描+渗透；Codex 订阅（`codex login`）与 Claude Code 订阅（`claude auth login`）只能做代码扫描、不能渗透。计费走各自账号/套餐。
- **数据处理**：数据在 `~/.openhack`（可用 `OPENHACK_HOME` 或 `--home` 改）；扫描尊重 `.gitignore` 与 `.openhackignore`，跳过 symlink 与常见凭据/依赖/构建路径；API Key 明文存 `credentials.json`（owner-only 权限），不经仪表盘 API 返回、不进报告，环境变量优先。
- **遥测**：安装与每次更新各发一条匿名事件到 telemetry.openhack.com（含版本、OS、处理器类型、随机安装 ID，不含项目/代码/目标/findings/provider/模型/用量，不存 IP）；可在 Settings 关，或 `openhack config set telemetry off` / `OPENHACK_TELEMETRY=0` / `DO_NOT_TRACK=1`。更新检查默认开（每天几次查 GitHub），可关（Settings、`openhack config set updateCheck off` 或 `OPENHACK_NO_UPDATE_CHECK=1`）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

macOS、Linux 或 WSL 2：
```sh
curl -fsSL https://install.openhack.com | sh
```
脚本校验发布包 SHA-256，把 `openhack` 装到 `~/.local/bin`（许可声明在旁边的 `openhack-licenses`），无需 sudo、不改 shell profile；找不到命令时 `export PATH="$HOME/.local/bin:$PATH"`。当前安装器选 v2.1.1；指定版本/目录：
```sh
curl -fsSL https://install.openhack.com | sh -s -- --version 2.1.1 --install-dir "$HOME/.local/bin"
```
也可从 GitHub Releases 手动下载对应系统压缩包（darwin-arm64 / darwin-x64 / linux-arm64 / linux-x64 的 `.tar.gz`，各有独立 SHA-256 校验文件），解压运行；macOS 包经 Developer ID 签名与 Apple 公证。v2 之前的发布是旧 harness，脚本装不了。

要求：一个 AI provider；渗透另需 Docker。不需要 Bun、Node.js、Python。Linux 构建需 glibc，不支持 Alpine/musl。Windows 在 WSL 2 发行版内装跑（不要从 PowerShell 跑），项目用 Linux 路径，渗透需 Docker 对该发行版可用（如 Docker Desktop 的 WSL 集成，WSL 里 `docker version` 须显示 Server 版本）。

以上命令只记录：`curl | sh` 远程脚本执行、下载运行二进制、填 provider Key 都须用户确认后才做，不自行执行。

## 核心用法

启动仪表盘（引导接 provider、选模型、选项目、开扫）：
```sh
openhack
```
关浏览器后仍在跑；`openhack` 重开，`openhack dashboard stop` 停；`--no-open` 不开浏览器，`--port 6970` 改端口。

终端扫描与常用命令（README Terminal commands 段）：
```sh
openhack scan [PATH]                 # 扫项目，默认当前目录
openhack scan . --workers 4 --steps 20
openhack scan . --context 'Multi-tenant API; verify tenant isolation.'
openhack scan . --json --fail-on high
openhack scans                       # 本项目历史；--all 看全部
openhack show SCAN_ID
openhack resume SCAN_ID --steps 30
openhack findings --severity high --state open
openhack status SCAN_ID:FINDING_ID resolved
openhack note SCAN_ID:FINDING_ID 'Reviewed the authorization boundary.'
openhack providers                   # 哪些 provider 就绪
openhack config                      # 看设置
openhack docker status               # Docker 是否就绪
openhack dashboard status            # 或 dashboard stop
openhack version
openhack COMMAND --help              # 完整参考
```
选 provider/模型/推理强度：`openhack config set provider codex`、`openhack config set model gpt-6-sol`、`openhack config set reasoning high`（换 provider 会选其默认模型；恢复的扫描保留原 provider/模型/配置）。

细节：进度输出走 stderr，`--json` 报告走 stdout；退出码 0 完成、1 失败/部分/输入无效、2 有 open 的已验证 finding 达到 `--fail-on`、130 取消。Ctrl+C/Stop/`openhack dashboard stop` 存检查点；恢复要求源码未变，变了就新开扫描。部分扫描（partial）的 findings 可用但工作未完成，不等于代码干净。更新：`openhack update` / `openhack update check`（校验 SHA-256 与签名，扫描/渗透运行中拒绝更新；v2.0.0 无更新器，须重跑安装器）。

可选的 OpenHack 账号邮箱验证（默认关）：渗透时给需要邮箱验证码/链接注册的流程提供 `inbox.openhack.com` 只收地址；开启需 `OPENHACK_ACCOUNT=1` 启动后在 Settings 登录，邮件 7 天后删除，托管邮箱据 README 还在搭建中。

## 注意事项/限制

- 授权是硬边界（见顶部）：渗透与 PoC 只对自有或书面授权目标；测试账号密码不经仪表盘 API 返回，交给引擎容器后离开主机磁盘。
- 扫描不是离线的：源码摘录与路径发给所接 AI provider，受其用量与留存政策约束（OpenAI API 请求用 `store: false`）；敏感路径先加进 `.openhackignore`。
- 花费：扫描按 provider 计费，默认 $50 上限（价格已知时），订阅与未定价模型花费显示 unknown；开扫前确认模型与上限。
- API Key 明文落盘（owner-only 权限）；自定义端点可填 bearer token、其他 header 的 Key 或无 Key，填前确认端点可信。
- 订阅型 provider（Codex/Claude Code）需当前版官方 CLI，OpenHack 在隔离临时目录里禁用其执行工具运行、不复制登录 token；每轮工具调用重启 CLI，扫描较慢；且不能做渗透。
- 遥测与更新检查默认开（内容见上），介意就先关再用。
- README 未覆盖的命令参数与引擎细节查 `openhack COMMAND --help` 与仓库文档，不要编造。
