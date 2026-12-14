# LangBot 多平台 AI 聊天机器人

一句话：开源平台，把 AI 助手接入 Slack、Discord、Telegram、微信、QQ、飞书等聊天应用，
做社群运营、团队助手、例行自动化与客服问答；可自托管或用在线版。

官方仓库：https://github.com/langbot-app/LangBot
官网：https://langbot.app ；文档：https://langbot.app/docs/en/insight/guide
在线版：https://cloud.langbot.app ；扩展市场：https://space.langbot.app/market
许可：Apache 2.0，可商用（README 称有企业支持）。

## 什么时候用

- 社群：在 Discord/Telegram/QQ 群里答疑、参与讨论、维持秩序，新人按社群文档引导。
- 团队：接 Slack/飞书/钉钉/企业微信，在聊天里搜内部文档、总结讨论、处理例行请求。
- 自动化：定时提醒、活动报名、告警转发等 workflow，由时间或平台事件触发；
  可接已有 n8n 流程，或在 LangBot 可视化画布上搭。
- 客服：把产品指南/FAQ/价格放进知识库，在企业微信客服或微信公众号里答常见问题。
- 已有 Dify/Coze/n8n/Langflow 应用，想把它接到多个聊天渠道，而不是重写一个 bot。

## 支持范围（README）

官方维护平台：Discord、Telegram、Slack、LINE、QQ（个人号与官方 Bot：频道/私聊/群聊）、
微信（个人微信与公众号）、企业微信（应用消息、客服、AI Bot）、飞书 Lark、钉钉。
社区维护（不在官方测试覆盖内）：KOOK、Matrix（可桥接 Signal/WhatsApp 等）、
Mattermost、Satori、WhatsApp（Business Cloud API）。
各平台 streaming/媒体支持差异见文档 Platform Features 页。

模型与工具：OpenAI、Anthropic Claude、Google Gemini、DeepSeek、Qwen/阿里云百炼、
智谱、Moonshot、xAI 等云模型；本地 Ollama、LM Studio；
可接 Dify、Coze、n8n、Langflow 应用，并通过 MCP 接外部工具。

能力：多轮上下文、tool calling、图片与文件、streaming、隔离代码沙箱；
Web dashboard 管理 bots、processors（Chat / Agent / Workflow）与知识库，不用手改配置；
可邀请队友协作；从扩展市场装 plugins、MCP servers、Skills，或自己写 plugin。
企业向：异常处理、限流、访问控制、敏感词过滤；消息历史/模型调用日志/用量与成功率监控告警；
多用户 workspace 固定角色（配置、日常运营、只读）；授权成员可导出消息/日志/反馈为 CSV。

## 安装/部署（照 README 记录，需用户确认后才装，勿自行执行）

1. LangBot Cloud（README 推荐）：https://cloud.langbot.app ，无需写代码/租服务器；
   免费档含 LangBot Models，不必自备 API key，QQ 等平台可扫码连接。
2. 一行自托管：
```bash
curl -fsSL https://langbot.app/install.sh | bash        # macOS / Linux
irm https://langbot.app/install.ps1 | iex               # Windows PowerShell
```
   会装 LangBot CLI（`lbctl`，仓库 langbot-app/langbot-cli）并以原生（自动配 Python）
   或 Docker 启动，无需管理员权限；完成后打开 `http://localhost:5300`；升级跑 `lbctl upgrade`。
3. Docker Compose：
```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```
4. 其他：Zeabur / Railway 一键模板；文档另有 Docker、Manual、宝塔、Kubernetes 部署页。

上手三步：选聊天应用 → 选 AI → 发一条测试消息。

## 给 agent 的接口

- 内置 MCP Server：`/mcp` endpoint，API key 鉴权（dashboard 的 API & MCP 处配置），
  管理 bots、processors、plugins、models。
- CLI `lbctl`：经 Service API 从终端操作运行中的实例。
- 仓库内 `skills/`：覆盖 plugin 开发、核心开发、端到端测试、部署、MCP 用法；
  仓库根 `AGENTS.md` 有架构说明与开发约定。
- `https://langbot.app/llms.txt`：给 AI agent 的机器可读部署指引（README 给了可直接复制的 prompt）。
- LangBot Space MCP Server：Personal Access Token 鉴权，搜/看扩展市场的 plugins、MCP servers、Skills。

## 注意事项/限制

- 一行安装是 `curl | bash` / `irm | iex`，执行前须用户明确确认；本技能只记录，不执行、不注册云账号。
- 个人微信/QQ 个人号等非官方接入方式有平台封号与合规风险，上线前提醒用户评估，
  优先官方 Bot/公众号/企业微信等正规通道（README 未承诺个人号稳定性）。
- 社区维护的 adapter 不在官方测试覆盖内，故障预期要放低。
- 模型 API key、平台 token 等凭证只进 LangBot 配置/密钥管理，不写进聊天与技能文件。
- README 未给出 `lbctl` 子命令全表与配置文件字段，需要时查文档/llms.txt，不要编造。
