# MLflow 开源 AI 工程平台

一句话：开源 AI 工程平台，面向智能体、LLM 与 ML 模型——帮团队调试、评估、监控和优化生产级 AI 应用，同时控制成本、管理模型与数据的访问；也可完全自托管。

官方仓库：https://github.com/mlflow/mlflow
许可：Apache License 2.0（GitHub 仓库页标注 Apache-2.0，仓库含 LICENSE.txt，2026-12-28 核查）。官网/文档：mlflow.org（README 链接 Website / Docs / Try Demo）。

## 什么时候用

- LLM/智能体应用：要全链路追踪（tracing）看 agent 行为、监控生产质量/成本/安全时。
- 评估：系统化跑评估、跟踪质量指标随时间变化、在上线前抓回归时。
- Prompt 管理与优化：给 prompt 做版本、测试、部署与血缘追踪，或自动优化 prompt 时。
- 统一模型接入：要用一个 OpenAI 兼容网关管多家 LLM provider 的路由、限流、回退与成本时。
- 传统 ML：实验跟踪、模型评估、模型注册与部署的完整生命周期管理时。
- 不适合：只需要单个模型的一次性调用、没有任何追踪/评估/版本需求时——平台偏重，先想清要的是可观测与治理还是简单调 API。

## 里面有什么 / 核心功能（README）

LLMs & Agents（支持 Python、TypeScript/JavaScript、Java 及其他语言，原生集成 OpenTelemetry 与 MCP）：
- Observability：捕获 LLM 应用与智能体的完整 trace 做深度行为分析，基于 OpenTelemetry，支持任意 LLM provider 与 agent 框架；监控生产质量、成本与安全。
- Evaluation：系统化评估、跨时间跟踪质量指标、上线前抓回归；50+ 内置指标与 LLM judges，也可自定义。
- Prompts & Optimization：prompt 版本化、测试、部署与完整血缘追踪；用算法自动优化 prompt。
- AI Gateway：统一 API 网关管全部 LLM provider，OpenAI 兼容接口，路由、限流、回退、成本控制，内置凭据管理、guardrails 与流量切分做 A/B 测试。

Model Training（ML 生命周期全套）：
- Experiment Tracking：跨实验跟踪模型、参数、指标与评估结果。
- Model Evaluation：与实验跟踪集成的自动评估工具。
- Model Registry：协作管理模型完整生命周期。
- Deployment：部署到批处理与实时打分（Docker、Kubernetes、Azure ML、AWS SageMaker 等）。

集成与托管：
- README 称提供 60+ 框架的一行自动追踪，集成面覆盖 OpenTelemetry、Python/TS/Java 的 agent 框架（LangChain、LangGraph、CrewAI、LlamaIndex、Vercel AI SDK、Spring AI 等）、各模型 provider（OpenAI、Anthropic、Gemini、Bedrock、Ollama、DeepSeek、Qwen 等）、网关与工具——完整清单见 README 链接的 full integrations list。
- 托管：本地、本地集群、云平台或托管服务均可；全开源可自托管完整平台（tracing、evaluation、prompt management、AI Gateway），用 Docker、Kubernetes 或任意云；README 列的托管选项含 Databricks、Amazon SageMaker、Azure ML、Nebius、Red Hat OpenShift AI 与 Self-Hosted。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

README 的「Get Started in 3 Simple Steps」没有单独的 pip install 步骤，而是用 uvx 直接起服务（前提是本机有 uv/uvx，README 未展开其安装，查 mlflow.org 文档）：

1. 起 MLflow Server：
```sh
uvx mlflow server
```
2. 在代码里开日志（见核心用法）。
3. 跑自己的代码，在 http://localhost:5000 的 MLflow UI 看 traces 与指标。

README 还给出「最快上手」的 setup wizard（在项目 Git 仓库里运行，需已装 Claude Code、Codex 或 OpenCode 之一，它引导连 MLflow server 或 Databricks workspace，再启动 coding agent 给应用加 tracing）：
```sh
curl -LsSf https://mlflow.org/wizard/setup.sh | sh
```
以上命令只记录：`curl | sh` 管道执行脚本、起本地服务都须用户确认后才做，**勿自行执行**，尤其不要照跑 curl 管道脚本。Python 包方式安装（pip install mlflow 等）README 本页未写，需要时查 mlflow.org 官方文档，不要编造。

## 核心用法（README 三步示例）

1. 起服务：`uvx mlflow server`。
2. 开日志——在应用代码里指向本地 server 并开自动记录（README 以 OpenAI 为例）：
```python
import mlflow

mlflow.set_tracking_uri("http://localhost:5000")

mlflow.openai.autolog()
```
3. 正常跑自己的代码（README 示例用 OpenAI client 发一条 responses.create），然后在 http://localhost:5000 的 MLflow UI 里看 traces 和指标。

更深的用法（评估、prompt 注册与优化、AI Gateway 配置、实验/模型注册 API、各框架的 autolog 写法）README 本页只给功能概览与 mlflow.org 文档链接，具体 API 查官方文档，不要凭记忆编函数名与参数。

## 注意事项 / 限制

- README 数字为项目方自述（如月下载量 6000 万+、60+ 框架一行追踪、50+ 内置指标），当参考不当保证；版本与功能演进以 mlflow.org 文档与仓库 Releases 为准。
- 自托管要自己运维 server 与存储（Docker/Kubernetes/云）；托管服务（Databricks 等）可能涉及账号与费用，未经用户确认不要注册或开通。
- AI Gateway 涉及集中管理各 provider 的凭据：Key 只按用户确认的方式存放，绝不写进聊天、文件或技能记录。
- 追踪会记录 LLM 请求/响应内容：接生产数据前先想清隐私与留存，敏感内容不要默认全量落盘。
- 本页 README 未覆盖的安装细节（如 pip 安装、数据库后端、鉴权配置）查 mlflow.org 官方文档，不要编造。
