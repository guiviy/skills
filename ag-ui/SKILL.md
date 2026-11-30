# AG-UI — Agent 与前端应用之间的事件协议

## 是什么

AG-UI（Agent-User Interaction Protocol，https://github.com/ag-ui-protocol/ag-ui ，约 20k stars）是一个开放、轻量、**事件驱动**的协议，标准化「AI Agent 如何与面向用户的应用通信」。它解决的问题是：Agent 不是一问一答的——它流式吐字、中途调工具、更新共享状态、停下来等人批准、派生子 Agent——每家框架各搞一套前端对接，无法复用。AG-UI 把这统一成一条双向事件流：Agent 发出带类型的事件，任何客户端（Web、移动端、终端、Slack）都能渲染，与 Agent 用什么框架无关。

在协议栈里的位置（官方的三分法）：**MCP** 给 Agent 工具与上下文，**A2A** 让 Agent 与 Agent 协作，**AG-UI** 把 Agent 带到用户面前。三者互补，一个 Agent 常用全套。

现状：**AG-UI 1.0** 已发布（2026-09-30）——稳定的冻结规范 + JSON Schema，TypeScript、Python、.NET 三套 SDK 由 Schema 生成，文档承诺 0.x 与 1.0 双向兼容。已被 Google、Microsoft、Amazon、Oracle 采用，内置于 LangChain、CrewAI、Mastra、Google ADK、Pydantic AI、AWS Strands 等主流框架；由 CopilotKit 团队主导维护。

核心模型：

- 客户端发一个 **`RunAgentInput`** 启动一次运行：包含对话、前端提供的工具、共享状态与上下文。
- Agent 回流 **31 种类型化事件、8 大类**：运行生命周期（RUN_STARTED / RUN_FINISHED / RUN_ERROR / STEP_*）、文本消息（TEXT_MESSAGE_START / CONTENT / END）、工具调用（TOOL_CALL_START / ARGS / END / RESULT）、状态（STATE_SNAPSHOT 全量、STATE_DELTA 用 JSON Patch 增量、MESSAGES_SNAPSHOT）、推理、活动、子 Agent（SUBAGENT_STARTED 等）、透传（RAW / CUSTOM）。
- **人机协同靠 interrupt**：运行可以以中断收尾，用户批准/编辑/拒绝后，下一次运行接着来。
- 传输无关：规范定义了 HTTP + SSE 与 HTTP + Protobuf 二进制两种绑定，中间件可把其他来源的事件适配进来。

## 什么时候用

- 给 Agent 产品做前端时：想让 UI 实时显示流式文本、工具调用过程、共享状态变化和审批中断，又不想为每个 Agent 框架各写一套对接。
- 同一个 Agent 要同时供 Web、移动端、终端等多个前端时：后端只发 AG-UI 事件，各端各自渲染。
- 做框架选型/架构设计时：把 AG-UI 与 MCP、A2A 分工想清楚，前端层选 AG-UI 就不用自研流式协议。

不适合：纯后端批处理、没有用户界面的 Agent（没有「前端」就用不上它）；以及只想调一个模型 API 的简单场景。

## 怎么接入

只存技能文件，不用现在装。

**1. 脚手架起新应用**

官方 CLI 可生成已接好线的前端（CopilotKit on Next.js 或终端客户端），并对接你选的 Agent 框架（命令以仓库 README 的 Quick start 为准）。

**2. 直接说协议（最小实现，约 30 行）**

Agent 端就是一个 HTTP 端点：收 `RunAgentInput`，回流事件。Python：

```
pip install ag-ui-protocol fastapi uvicorn
```

用 `ag_ui.core` 的事件类（RunStartedEvent、TextMessageContentEvent 等）+ `ag_ui.encoder.EventEncoder` 把事件编码成 SSE 流返回。

客户端 SDK：

```
npm install @ag-ui/client          # TypeScript
pip install ag-ui-protocol         # Python
dotnet add package AGUI.Client     # .NET
```

客户端调 `agent.runAgent(...)` 并订阅各类事件回调（如 `onRunStartedEvent`）渲染 UI。

**3. 用现成框架**

LangChain、CrewAI、Mastra、Pydantic AI、Google ADK、Strands 等都有官方 AG-UI 集成/中间件，把框架原生输出翻译成 AG-UI 事件，前端只对协议编程。

## 核心用法

- **先想清状态模型**：前端与 Agent 共享的状态用 STATE_SNAPSHOT 打底、STATE_DELTA 增量同步，别用文本消息硬塞状态。
- **工具分两种**：后端工具由 Agent 自己执行，前端工具（frontend tools）由 Agent 发起、应用执行后回结果——适合「让 Agent 操作 UI」类场景。
- **审批流用 interrupt**：高风险动作前让运行以中断结束，前端渲染批准/编辑/拒绝，用户决定后以新运行续上，并把决定带回。
- **兜底用 RAW / CUSTOM**：标准事件装不下的东西走透传，但能用标准事件就别滥用透传，否则跨端兼容就没了。
- **练手**：官方 AG-UI Dojo 里每个构建块（流式、工具、状态、人工介入等）都有可跑的 live demo。

## 注意事项

- 1.0 之前版本迭代很快，网上老教程的事件名与字段可能对不上；以 1.0 规范和 JSON Schema 为准，SDK 尽量用与规范同代的版本。
- 协议只管事件，不管 UI 长什么样、也不管鉴权——登录、权限、限流要自己在端点外层做。
- AG-UI 不替代 MCP / A2A：工具接入走 MCP、Agent 间协作走 A2A，三层各管一段，别把工具协议硬塞进 AG-UI。
- 与用户现行工作的关系：aivorka 等自建 AI 前端若将来要做流式输出、工具过程可视化，AG-UI 是现成的标准答案，不必自研协议；当前只存技能备用。

## 相关链接

- 仓库：https://github.com/ag-ui-protocol/ag-ui
- 文档：https://docs.ag-ui.com
