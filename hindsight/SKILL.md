# Hindsight：让 agent 学会、而不只是记住的长期记忆系统

一句话：MIT 开源的 agent 记忆系统，重点不在回放对话历史，而在让 agent 随时间学习；官方称其在 LongMemEval 长期记忆基准上为 SOTA（结果见 benchmarks.hindsight.ai）。

官方仓库：https://github.com/hindsightai/hindsight

## 什么时候用

- 给对话/自主 agent 加长期记忆：按用户个性化、记住偏好与事实、跨会话延续。
- 需要比 RAG/知识图谱更强的记忆组织：世界事实、agent 自身经历、观察（observations）、心智模型（mental models）四类记忆。
- 编程 agent 的项目长期记忆：按仓库自动建 bank（git 历史+过往会话），启动时注入，含架构/约定/进行中工作的整理页。
- 简单 n8n 类工作流也能用，但官方提示可能过重（overkill）。

## 安装方式（仅记录，需用户确认后才装）

推荐 Docker 起服务端（需一个 LLM key；支持 25+ provider，含本地 `ollama`/`lmstudio`/`llamacpp`、任意 OpenAI 兼容端点、以及 `openai-codex`/`claude-code` 等订阅型 provider 免 key）：

```bash
export OPENAI_API_KEY=sk-xxx
docker run -it --pull always --name hindsight --restart unless-stopped -p 8888:8888 -p 9999:9999 \
  -e HINDSIGHT_API_LLM_API_KEY=$OPENAI_API_KEY \
  -v hindsight-data:/home/hindsight/.pg0 \
  images.hindsight.ai/hindsight:latest
# API: http://localhost:8888  UI: http://localhost:9999
```

其他形态：外部 PostgreSQL 用仓库 `docker/docker-compose` 的 `docker compose up`；裸机 `pip install hindsight-api` 后跑 `hindsight-api`；Kubernetes 用 Helm chart `oci://images.hindsight.ai/charts/hindsight`；不想自建可用托管 Hindsight Cloud（用量计费，客户端指向 `https://api.hindsight.ai`，属付费服务需用户确认）。

客户端：`pip install hindsight-client -U`（Python）、`npm install @vectorize-io/hindsight-client`（Node/TS）、Go 包、或 CLI。Python 也可嵌入式免服务端：`pip install hindsight-all -U`（Intel Mac 用 `hindsight-all-slim`），用 `HindsightServer` 上下文管理器起内嵌服务。

## 核心用法

三大操作 retain / recall / reflect（Python 示例）：

```python
from hindsight_client import Hindsight
client = Hindsight(base_url="http://localhost:8888")
client.retain(bank_id="my-bank", content="Alice works at Google as a software engineer")
client.recall(bank_id="my-bank", query="What does Alice do?")
client.reflect(bank_id="my-bank", query="Tell me about Alice")
```

- retain：用 LLM 抽取事实、时间、实体与关系并规范化入索引；可带 `context`、`timestamp`。
- recall：语义向量 + BM25 关键词 + 图（实体/时间/因果）+ 时间范围四路并行，RRF 融合并经 cross-encoder 重排，按 token 上限裁剪。
- reflect：对已有记忆做更深分析、建立新联系、回答需深思而非查表的问题；受 bank 的 disposition traits（skepticism/literalism/empathy）影响。
- bank 是隔离的记忆库（一人/agent/项目一个“大脑”），严格隔离不串；可从 bank templates 声明式创建。
- observations：后台把相关事实巩固成去重的、带证据引文与 proof count 的信念，新证据是修正而非覆盖。
- mental models / pages：预先定义问题，Hindsight 写好答案并后台更新，读取只是查库、无 LLM 调用；pages 是类 wiki 的活文档，可投影成磁盘上的 Markdown。
- 最省事接入是 LLM Wrapper：`pip install hindsight-litellm` 后 `wrap_openai(OpenAI(), bank_id="user-123", hindsight_api_url="http://localhost:8888")`，每次调用前自动 recall、后自动 retain（`wrap_anthropic()` 同理，底层 LiteLLM 覆盖 100+ 模型）。
- MCP：每个服务端自带按 bank 的 MCP 端点 `http://localhost:8888/mcp/{bank_id}/`，默认开启，暴露 retain/recall/reflect 为工具。
- 编程 agent 一键接入：`npx @vectorize-io/hindsight-coding-agents install all`（或指定 `claude-code` 等），支持 Claude Code、Codex、Cursor、Copilot CLI、opencode 等；摄取自动，无 setup 命令。
- 60+ 集成：LangGraph/LangChain、LlamaIndex、CrewAI、Pydantic AI、OpenAI Agents SDK、n8n、Dify、Obsidian 等，多数免改代码。
- 可选 decision models（`hs-decide-1-flash` 等小模型）承担 recall/巩固/reflect/pages 内的细小判断，减少发给主 LLM 的请求。

## 注意事项 / 限制

- 服务端需要 LLM provider（key 或本地模型）；retain/reflect 都走 LLM，成本与延迟随之而来，选 provider 时算进去。
- 平台：Linux/macOS Apple Silicon/Windows 的 Docker、pip、嵌入式 DB（pg0）均支持；Intel Mac 的 pip 需注意用 slim 包。
- 生产存储为 PostgreSQL + pgvector（或 Oracle AI Database 23ai）；配置分层 global env → tenant → bank；有 Prometheus 监控、admin CLI、webhooks。
- 多语言默认保留原文语言与实体原文字形（如张伟不转拼音）。
- Memory Defense 是可选的按 bank 策略：retain 时扫描 45 种密钥/PII 模式，脱敏或拦截；默认不开启，存敏感内容前先想清楚。
- 基准数字为官方/合作方报告口径，引用时注明来源（benchmarks.hindsight.ai 持续更新）。
