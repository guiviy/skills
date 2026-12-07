# OpenUI — 生成式 UI 的开放标准

## 是什么

OpenUI（https://github.com/thesysdev/openui）是 Thesys 的开源全栈、框架无关的**生成式 UI 框架**，MIT 协议。核心是 **OpenUI Lang**：一种紧凑、流式优先、按行组织的语言，专供模型生成 UI。LLM 不再只返回文字，而是返回结构化的 UI 指令，边流式输出边实时渲染。

流水线：组件库 → 生成系统提示词 → LLM → OpenUI Lang 流 → 渲染器 → 实时 UI。模型只能生成开发者定义并注册过的组件，组件 props 用 Zod schema 做类型约束。

自称的 token 效率：比等价 JSON 少最多 67% token（厂商自测，tiktoken GPT-5 编码器、7 个场景；总计 4,800 vs 10,180 token，比 Vercel 的 json-render 少 52.8%），渲染更快（自称 60 tok/s 下 4.9s vs 14.2s 延迟）。**这些是厂商自己的 benchmarks/ 目录数据，未独立验证**。

## 什么时候用

- 做 AI 聊天助手、Copilot 或 Agent，希望回答渲染成实时界面（仪表盘、图表、表单、表格、定价页、邮件）时。
- 给现有聊天应用加生成式 UI 时（React、Vue 3、Svelte 5、Angular、assistant-ui、CopilotKit、LangChain/LangGraph）。
- 做 Agent 生成的实时仪表盘（每次打开都拉新数据）时。
- 多端需求：Web、移动端、邮件（经 `@openuidev/react-email`），以及 CDN/iframe 免构建嵌入。

不适合：Python 后端——没有 Python SDK，需从 JS 的 `lang-core` / `server` 源码移植（`examples/app-frameworks/fastapi` 演示了用 Python 拼 Gateway 系统提示词）。

## 怎么安装 / 使用

**最快起步（脚手架一个能跑的应用）：**

```bash
npx @openuidev/cli@latest create --name genui-chat-app
```

**按框架装包：**

```bash
npm install @openuidev/react-lang @openuidev/react-ui   # React
npm install @openuidev/lang-core                        # 框架无关后端 / 提示词生成
npm install @openuidev/langchain @langchain/langgraph   # LangChain / LangGraph
# Vue / Svelte / Angular：@openuidev/vue-lang / svelte-lang / angular-lang
# A2UI 协议：@openuidev/a2ui zod
```

**Agent 流程**：定义组件库 → 用它生成系统提示词（`lang-core` 的 `generateSystemPrompt`，或 `npx @openuidev/cli generate`）→ 发给模型 → 流式返回 OpenUI Lang → 用 `<Renderer />` / `AgentInterface` 渲染。

**推理**：项目引导用户走 **OpenUI Gateway**（OpenUI Cloud）调模型——流式中校验并自动修复 OpenUI Lang（Autofix）、开发用免费模型、BYOK（OpenAI/Anthropic/Google 的 key）、提供商 fallback、模型定价不加价（内置工具/搜索/Autofix 消耗 credits）。也支持直连提供商，但会失去流式 Autofix（除非另外接线）。

**API key 处理**：只有用户自己创建 key——在自己终端跑 `npx @openuidev/cli@latest generate-api-key`，或在 Thesys Console 创建，存为服务端 `THESYS_API_KEY`（绝不放进浏览器代码；客户端 key 是 `pk-th-…`，服务端 key 是 `sk-th-…`）。

**部署**：`npx @openuidev/cli@latest deploy`。

## 官方 Agent 技能

OpenUI 自带官方 Agent 技能（Claude Code、Codex、Cursor、Copilot 等），维护在另一个仓库 **`thesysdev/skills`**：

```bash
npx skills add thesysdev/skills --skill openui
```

覆盖组件库设计、OpenUI Lang 语法、系统提示词生成、渲染器、SDK 包、畸形 LLM 输出调试，`SKILL.md` + 15 个参考文件（new-app、existing-app、gateway、gateway-responses、direct-provider、autofix、search、component-library、agent-interface、artifacts、dashboards、theming、reliability、deploy、openui-lang、examples）。也可以用 `npx @openuidev/cli@latest setup-agent` 把一份拷贝加进项目的 AGENTS.md。

## 核心用法

- 流式渲染器（React、Vue、Svelte、Angular）；内置组件库（图表、表单、表格、布局）与预制聊天 UI（`AgentInterface`、`ThemeProvider`）。
- 提示词直接由允许的组件集生成；受控渲染（模型只能用已注册组件）。
- A2UI v1.0 协议客户端（`@openuidev/a2ui`）、经 AG-UI 的 LangChain/LangGraph 流式传输、assistant-ui 的 tool-UI 渲染器、浏览器 bundle（`window.__OpenUI`）免构建嵌入。
- Agent 实时仪表盘（`defineDashboard`、创建/编辑/获取工具、固定/分享/重命名/删除）、工具输出的 artifacts、给 Agent 用的网页/图片搜索 API、主题（浅色/深色/跟随系统）、DevTools 检查小部件、可靠性监控。

## 注意事项

- **生态以 JS/Node 为先**；Python 要手工移植。
- **Gateway 依赖**：推荐路径经 Thesys 的托管 Gateway（OpenUI Cloud）走推理——是带 credits/套餐的厂商服务；免费模型额度与套餐/消费上限适用（所有计费拒绝都以 HTTP 429 + error `type` 返回，如 `limit_exceeded`、`promotion_blocked`）。直连模式存在，但失去流式 Autofix。
- **版本错位风险**：仓库 `main` 可能领先于已发布的 npm 版本；技能本身建议先查 `npm view @openuidev/react-ui version`，并以已装的 `node_modules` 代码为准、而非文档。
- 模型输出质量仍取决于模型——畸形的 OpenUI Lang 需要 Gateway 的 Autofix 纠正或按技能的 `autofix.md` 流程处理；生成的 UI 只会和开发者定义的组件库一样好。
- 仓库提醒：**OpenUI 没有官方加密货币/代币**——任何用这个名字的资产都与项目无关。
- npm 发布状态、当前包版本、脚手架/CLI 命令是否能跑成功，本次未核实（未安装、未运行）；README 未写 Node/npm 版本要求。

## 相关链接

- 仓库：https://github.com/thesysdev/openui
- 文档 / 官网：https://www.openui.com（文档索引：https://www.openui.com/llms.txt）
- Agent 技能仓库：https://github.com/thesysdev/skills（技能在 `skills/openui/SKILL.md`）
- 技能列表：https://agentskills.io
- Gateway 模型与定价：https://www.openui.com/cloud/gateway/models、https://www.openui.com/docs/gateway/pricing-credits
- Thesys Console（API key）：https://console.thesys.dev
