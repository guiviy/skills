# OpenAI Sentry — Muse 适配版

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/sentry （2026-12-13 克隆核查仍存在）；openai/skills 已 deprecated（未归档，最后提交 2026-06-23）。
- 现行对应在 https://github.com/openai/plugins 的 `plugins/sentry`（插件 MIT，含 MCP https://mcp.sentry.dev/mcp），但其内嵌技能是旧版：用自带 scripts/sentry_api.py + SENTRY_AUTH_TOKEN 直调 API；curated 版已于 2026-04-09（d4a9df5 #336）改为 Sentry CLI 版。两版方法同为只读查 issue/event，工具面不同，引用时分清。
- 许可证：Apache-2.0（技能目录内 LICENSE.txt）。

## 学了什么（自述提炼）
- 定位：只读可观测——查 Sentry issue/event、汇总近期生产错误、拉基本健康数据，不做 resolve/assign 等写操作。默认窗 24h、环境 production、limit 20；程序化处理一律 `--json`（可 `--fields` 选字段减体积）；`sentry schema <resource>` 探 API 形状。
- CLI 版核心命令：`sentry issue list --query "is:unresolved environment:production" --period 24h --limit 20 --json --fields ...`（org/project 由 CLI 从 .env 的 DSN、源码、配置、目录名自动探测，错了才显式传 `<org>/<project>`）；`issue view <ABC-123>`（用 short ID 不用数字 ID）、`issue events`、`event view <org>/<project>/<event_id>`；`issue explain`（AI 根因）、`issue plan`（AI 修复计划）；兜底 `sentry api /api/0/... --method GET`。
- 输出纪律：列表给标题/short_id/状态/首末见/计数/环境/top tags 按最近排序；事件给 culprit/时间/环境/release/url；无结果明说；脱敏 PII（邮箱/IP）、不打原始堆栈、永不回显 token；明确要求不让用户在聊天贴完整 token、只让其本地设置后确认。
- 旧版脚本 sentry_api.py（255 行，plugins 版内嵌）：urllib 直调 https://sentry.io API，Bearer token 取自环境变量 SENTRY_AUTH_TOKEN，org/project/base-url 可由 SENTRY_ORG/SENTRY_PROJECT/SENTRY_BASE_URL 或参数给；四子命令 list-issues/issue-detail/issue-events/event-detail；游标分页、limit 封顶 50、5xx/429 重试一次；输出前默认脱敏邮箱/IP 与 email/ip 字段（--no-redact 可关）；event-detail 默认剔 entries（堆栈）除非 --include-entries。

## 安全排查
- 密钥：两版都需用户 Sentry 凭证（CLI `sentry auth login` 或 SENTRY_AUTH_TOKEN，只读 scope 如 project:read/event:read/org:read）。绝不索要/填写/回显 token；用户未启用账号时本技能不启用。
- 安装风险：CLI 版 SKILL.md 给的安装方式是 `curl https://cli.sentry.dev/install -fsS | bash` 管道执行远程脚本——Muse 侧不照跑；确需 CLI 时走包管理器/官方发布包并核来源，或用旧版脚本的只读 API 路线（仍需用户自有 token 经安全渠道注入环境，不经聊天）。
- 外发：仅向 Sentry 官方 API/MCP 发只读查询（org/project/查询条件）；返回的生产错误数据含用户 PII 与堆栈，汇总时脱敏、只摘必要字段，不整段转发、不落盘留存。
- 危险参数：`sentry api` 兜底可带任意 method——只许 GET；旧版脚本 --no-redact、--include-entries、--base-url（可指向自托管/任意主机，token 会发往该主机）默认不用，改 base-url 前确认是用户自有 Sentry 实例。
- 写文件/命令：技能与脚本均不写文件；explain/plan 是服务端 AI 分析（数据在 Sentry 侧处理），用前知会用户。
- 结论：只读设计本身克制；风险在凭证启用、curl|bash 安装与任意 API 兜底，三处设闸。

## Muse 适配映射
- Muse 无 Sentry 连接器，用户亦未提供 Sentry 账号/Key——本技能当前未启用，只作方法存档；不索要 Key、不代注册。
- 未启用期间能做的：用户贴出已脱敏的错误摘要/截图时，按输出纪律帮其归类、判优先级、拟排查清单；代码侧根因分析走正常开发流程。
- 将来用户自有 Sentry 并愿意启用时：优先其官方 MCP（plugins 版所指 https://mcp.sentry.dev/mcp）或只读 token 经安全凭证流注入后跑只读查询，scope 最小化（project:read/event:read/org:read），查询与汇总全程脱敏。

## 沙盒验收（2026-12-13）
- 只读验收：curated 版无脚本；本机未装 sentry CLI（未执行 curl|bash 安装）；plugins 版 sentry_api.py `--help` 正常、无 token 时正确报错退出 1、py_compile 通过；脱敏函数单元验证通过（邮箱/IP 字段与文本内邮箱/IP 均被替换）。
- 未连任何 Sentry 账号、未用真实凭证、未发真实查询。
