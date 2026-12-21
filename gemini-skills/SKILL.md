# Gemini Skills（Google 官方技能集仓库）

一句话：google-gemini 维护的 Agent 技能（skills）库，把 Gemini API、SDK 与模型/智能体交互的最新用法和最佳实践喂给编码助手，补模型训练截止后的知识缺口。

官方仓库：https://github.com/google-gemini/gemini-skills
许可：Apache License 2.0（Apache-2.0，仓库元数据明示）。
注意：README Disclaimer 明说这不是 Google 官方支持的产品（not an officially supported Google product），也不在 Google 开源漏洞奖励计划范围内。
与本地已有 `gemini-api-cli` 技能的区别：那个讲 `gemini-api` 命令行工具本身的用法；本技能讲这个 skills 仓库含哪些技能、怎么把它们装进各家 agent，不重复 CLI 细节。

## 什么时候用

- 用编码助手（Claude Code、Cursor、Codex、Antigravity 等）写 Gemini API 应用，怕它用过时模型名、旧 SDK 写法或漏掉最佳实践时，先给它装对应技能。
- 要做 Gemini 的 RAG/向量检索、实时音视频（Live API）、视频生成编辑等专门方向，仓库里有对应专项技能。
- README 称其评测中加技能后 agent 生成正确 API 代码的比例达 87%（Gemini 3 Flash）/ 96%（Gemini 3.1 Pro），细节见 README 链接的 Google 开发者博客。

## 仓库含哪些技能（README 表格）

- `gemini-api-dev`：用 Gemini API 建应用（Interactions API 与 Decisions API）——文本生成、多轮聊天、流式、函数调用、结构化输出、校准决策（`gemini-decision-2`）、图像生成与编辑（`gemini-nano-banana-3` / Nano Banana 3）、音乐生成与编辑（`lyria-4`）、音频转写（`gemini-transcribe-1`）、语音生成（TTS）、Voice Design、Voice Replication、托管智能体、Deep Research、已弃用模型护栏，以及 Python 与 TypeScript 两套 SDK。
- `gemini-api-cli`：在 shell 里用 `gemini-api` 调 Gemini API 的技能——文本与媒体生成（`image`、`tts`、`music`、`video`）、文件与 YouTube 分析、转写、Deep Research、Antigravity 沙盒、`--jq` / `--body` 脚本化。（CLI 本身用法见本地 `gemini-api-cli` 技能。）
- `gemini-embeddings-rag`：用 Gemini embeddings 与 File Search 建 RAG——`gemini-embedding-2`、`gemini-embedding-001`、检索设计、向量库、File Search stores、元数据过滤、引用。
- `gemini-live-api-dev`：实时双向音视频流应用——Gemini Live 1（`gemini-live-1`）、Gemini Live Duplex 1（`gemini-live-duplex-1`）、Live Interactions API（WebRTC 与 WebSocket，`v1beta`），及 `BidiGenerateContent` 相关模型；含交互级临时鉴权令牌、默认音色 `Fola`、语音活动检测、后台推理、异步工具、断线重连、实时翻译与实时转写。
- `gemini-omni-flash-api`：Gemini Omni 1.2 Flash（`gemini-omni-1.2-flash`）视频专项——视频编辑、图像/视频参考生成、首尾帧过渡、视频延长（每轮 3s–10s、总计至多 30s），走 Interactions API。
- `genie-4-live-world`：Genie 4（`models/genie-4`）实时交互 3D/视频世界生成与仿真——Live Interactions API（`interactions.connect`，WebRTC 与 WebSocket）、临时鉴权令牌、`world_setup`、键盘 `user_action` 控制、会话中途提示词转向。
- 原 `vertex-ai-api-dev` 已迁走，README 指向 `skills/cloud/gemini-api`（不在本仓库）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

Vercel skills CLI：
```sh
npx skills add google-gemini/gemini-skills --list                    # 交互浏览
npx skills add google-gemini/gemini-skills --skill gemini-api-dev    # 装单个技能
```

Context7 skills CLI：
```sh
npx ctx7 skills install /google-gemini/gemini-skills                  # 交互浏览
npx ctx7 skills install /google-gemini/gemini-skills gemini-api-dev  # 装单个技能
```

Antigravity：技能随 Antigravity 内置（设置 → Customizations → Build with Google Plugins）；或 AGY CLI：
```sh
agy plugin install https://github.com/google-gemini/gemini-skills
```

Claude Code（在 Claude Code 内执行）：
```
/plugin marketplace add google-gemini/gemini-skills
/plugin install gemini-skills@gemini-skills
```

Cursor：从 Cursor 插件目录装，或编辑器命令：
```
/add-plugin google-gemini/gemini-skills
```

OpenAI Codex：
```sh
codex plugin marketplace add https://github.com/google-gemini/gemini-skills
codex plugin add gemini-skills@gemini-skills
```

更多信息：README 链接到 AI Studio 文档中「给编码助手配 Gemini API MCP 与 Skills」一节。

## 核心用法

1. 按任务挑技能：写 API 应用装 `gemini-api-dev`，RAG 装 `gemini-embeddings-rag`，实时音视频装 `gemini-live-api-dev`，视频生成装 `gemini-omni-flash-api`，不必全装。
2. 用上面对应自己 agent 的那条安装路径装；`--list` 先看清仓库当前有哪些技能再选。
3. 装好后正常让 agent 写代码，技能负责提供当前模型名、API 形态与最佳实践上下文；具体 API 细节以技能内容与 AI Studio 官方文档为准。

## 注意事项/限制

- 技能只是给 agent 的上下文资料，不含 API Key、也不代付费用；调 Gemini API 仍需自己的 Key 与额度，付费功能先核成本。
- `npx skills` / `npx ctx7` 会下载并运行第三方 CLI 代码，执行前须用户明确确认；本技能只记录，不执行、不填 Key。
- 仓库更新快（模型名、技能增删、迁移如 `vertex-ai-api-dev` 已迁出），引用具体模型名/技能名时以仓库当前 README 为准，不要凭旧记录编造。
- README 未给出每个技能内部的完整指令与参数——要用时读仓库 `skills/` 目录下对应技能原文或官方文档。
- 非 Google 官方支持产品，出了问题走仓库 Issues，不要当成有官方 SLA。
