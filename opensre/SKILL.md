# OpenSRE — 开源 AI SRE / CI 故障调查 Agent

## 是什么

OpenSRE（https://github.com/Tracer-Cloud/opensre ，Tracer-Cloud 出品，Apache-2.0，约 13k stars）是一个跑在你自己基础设施上的开源 Agent，专治「CI 红了 / 线上告警了，但没人说得清为什么」。它读失败的 CI 运行记录或告警，顺着日志、指标和代码追根因，最后给出根因报告，CI 场景下还能把修复推到 PR 分支等人审。

当前定位是 CI/CD 可靠性 Agent，同时它也是一个可自搭的 AI SRE 框架：基于 LangGraph 的结构化调查流程（收集证据 → 并行验证多个假设 → 给出有证据支撑的结论，全程可审计），并附带合成故障模拟与评测环境，用来训练和评估 SRE Agent。状态：**Public Alpha**，核心流程可用但 API 和集成仍在变。

连接面很广：60+ 工具与服务——LLM 提供商（Anthropic、OpenAI、Codex、Gemini、OpenRouter、Ollama、Bedrock、NVIDIA NIM 等，可用自有模型）、可观测性（Grafana、Datadog、Sentry 等）、云与基础设施、数据库、事件管理、代码托管（GitHub、GitLab、Bitbucket、Jenkins）和 MCP。

## 什么时候用

- CI 频繁红、靠人肉翻日志定位太慢时：让它先跑一遍调查，出根因结论和（CI 场景下）待审的修复 PR，人只做复核。
- 有生产告警想结构化排查时：喂它告警 JSON，它按证据链调查而不是瞎猜。
- 想研究/自建 SRE Agent 时：它的调查图、假设验证和评测环境是现成的参考实现。

不适合：用户没有自有 CI/CD 和服务器运维场景时（这是给有基础设施的人用的）；也不适合直接对生产环境开自动修复——官方自己的安全指引就是先审报告、再谈自动化处置。

## 怎么安装

只存技能文件，不用现在装。

macOS / Linux：

```
curl -fsSL https://install.opensre.com | bash -s -- -gh
```

Homebrew（macOS）：

```
brew tap tracer-cloud/tap
brew install tracer-cloud/tap/opensre
```

Windows（PowerShell）：

```
& ([scriptblock]::Create((irm https://install.opensre.com/install.ps1))) -gh
```

装完先 `opensre setup` / 首次运行 `opensre` 完成登录与配置（首启会激活托管模型，也可改接自有模型）。部署形态除本机外还有 OpenSRE Cloud 托管网关、AWS EC2 和通用自托管三种。

## 核心用法

- **交互式 shell**：直接运行 `opensre` 进入 REPL，用自然语言描述故障或提问；支持 `/status`、`/cost`、`/sessions`、`/compact` 等斜杠命令。需要 TTY。
- **无头调查（脚本 / CI 里用）**：

```
opensre investigate -i tests/e2e/kubernetes/fixtures/datadog_k8s_alert.json
```

给它一份告警文件，非交互地跑完一轮调查并输出结论。
- **接数据源**：按引导把 Grafana、Datadog、Sentry、云厂商、GitHub 等接上，调查质量取决于它能看到多少信号；凭据一律用**只读**的。
- **本地演示**：仓库自带 Grafana + Loki 的本地 demo，一条命令跑出一次真实根因报告，先拿它验手感再接生产。

## 注意事项

- **Alpha 软件**：别把它的结论当终审，根因报告要人复核后才行动；它推的修复 PR 必须走正常代码评审。
- **权限最小化**：官方安全指引——只给只读凭据、限制网络暴露、每次调查留日志、先审报告再谈自动修复。一个能碰生产系统的 Agent，权限给大了出事就是大事。
- **隐私姿态**：设计上调查记录默认留在本地、不静默批量导出原始日志；但接了云端模型时，调查上下文会发给模型提供商，敏感日志先想清再喂。
- 与用户现行工作的关系：用户没有 CI/CD 运维场景，本技能属储备知识——知道有这么个开源 SRE Agent、它的调查范式和安全边界即可，真到要给某个项目接 CI 时再按名取用。

## 相关链接

- 仓库：https://github.com/Tracer-Cloud/opensre
- 官网/文档：https://opensre.com（Quickstart、FAQ、Security）
