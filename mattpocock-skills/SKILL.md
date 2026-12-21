# Matt Pocock Skills（Skills for Real Engineers）

一句话：Matt Pocock 日常自用的一套小型、可组合的 coding agent 技能集，针对需求对齐、术语冗长、代码跑不通、架构变泥球四类常见失败模式。

官方仓库：https://github.com/mattpocock/skills
许可：MIT License（仓库页标注）。
定位（README 自述）：做真实工程而非 vibe coding；技能小、易改、可组合，适用于任何模型；与 GSD/BMAD/Spec-Kit 等「接管全流程」的方法不同，不夺走使用者的控制权。

## 什么时候用

- 用 Claude Code / Codex / GitHub Copilot / Gemini CLI / Cursor 等 coding agent 做真实项目，想引入成套的工程纪律技能。
- 动手前想先对齐需求：用追问式技能把方案问透再写代码。
- 想给项目建共享术语表（GLOSSARY.md）与 ADR，减少 agent 啰嗦与命名不一致。
- 想给 agent 套上 TDD、系统化调试、代码评审、架构巡检等固定流程。
- 不适合：只想让框架全自动接管流程、或不愿按项目情况裁剪技能时（作者鼓励改成自己的版本）。

## 技能构成（README Reference）

分两类：user-invoked（只能由用户输入斜杠命令触发，负责编排）与 model-invoked（用户或 agent 均可触发，承载可复用的纪律）；
user-invoked 可调用 model-invoked，但不能调用另一个 user-invoked。

Engineering（日常代码工作）：
- user-invoked：`ask-matt`（选技能/流程的路由）、`grill-with-docs`（追问+建领域模型，同步更新 GLOSSARY.md 与 ADR）、
  `triage`（issue 状态机）、`improve-codebase-architecture`（架构巡检并出可视化 HTML 报告）、
  `setup-matt-pocock-skills`（每仓库跑一次的配置）、`to-spec`（把对话合成 spec 发到 issue tracker）、
  `to-tickets`（拆 tracer-bullet 工单）、`implement`（按 spec/tickets 实现，内含 /tdd 与 /code-review）、
  `implement-spec`（整份 spec 并行实现）、`wayfinder`（大工程拆决策工单图）、`retro`（复盘 agent 环境改进）。
- model-invoked：`prototype`（一次性原型）、`diagnosing-bugs`（分阶段诊断循环）、`research`（查一手来源并落引用文档）、
  `tdd`（红-绿-重构）、`domain-modeling`（打磨领域模型）、`codebase-design`（深模块设计纪律）、
  `code-review`（Standards 与 Spec 双轴评审）、`pr`（PR 正文形态）、`wizard`（给人走的交互式 bash 向导）。

Productivity（通用工作流，非代码专属）：
- user-invoked：`grill-me`（非代码追问）、`handoff`（压缩对话为交接文档）、`teach`（多会话教学）、
  `to-questionnaire`（把决策做成异步问卷）、`wait-what`（没听懂时按上下文重讲）。
- model-invoked：`grilling`（追问原语）、`writing-for-agents`（为 agent 写文档/技能的写法）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

原则：每个 agent 只选一种装法——插件版自动更新，skills.sh 版把可编辑文件复制进项目、手动更新；两者都装会每个技能出现两份。

- Claude Code：`claude plugin install mattpocock-skills@claude-plugins-official`（默认自动更新）。
- Codex：`codex plugin marketplace add mattpocock/skills` 后 `codex plugin add mattpocock-skills@mattpocock`（启动时自动更新）。
- GitHub Copilot（CLI 与 VS Code）：`copilot plugin marketplace add mattpocock/skills` 后
  `copilot plugin install mattpocock-skills@mattpocock`，并按 README 在 `~/.copilot/settings.json` 加 extraKnownMarketplaces 配置；
  VS Code 里用 Chat: Install Plugin From Source 输入仓库地址（每日更新）。
- Gemini CLI（手动更新）：分别对 `skills/engineering` 与 `skills/productivity` 路径执行
  `gemini skills install https://github.com/mattpocock/skills.git --path <path>`，更新即重跑。
- 其他 agent 或要可编辑文件（手动更新）：`npx skills@latest add mattpocock/skills -a <agent>`
  （README 列 cursor、opencode、devin、windsurf、amp、pi；省略 -a 可交互选择）；安装时务必包含 `setup-matt-pocock-skills`；
  更新用 `npx skills@latest update`，新技能需重跑 add。亦可按完整 commit SHA 固定安装单个技能（命令见 README），`skills-lock.json` 记录来源 commit。
- 装完在 agent 里对每个仓库跑一次 `/setup-matt-pocock-skills`：选 issue tracker（GitHub/GitLab/本地文件等）、
  triage 标签、文档保存位置。

注：以上均为 README 记录的命令，本技能只存档、不执行；真装时先经用户确认，且不要整包导入覆盖已有技能体系。

## 核心用法

1. 每次改动前先对齐：`/grill-me`（非代码）或 `/grill-with-docs`（代码，顺带建术语表与 ADR）。
2. 不确定用哪个技能时先 `/ask-matt` 路由。
3. 实现走 `/to-spec` → `/to-tickets` → `/implement`（内含 TDD 与代码评审）；大工程先 `/wayfinder` 拆图。
4. 排障用 `diagnosing-bugs` 的分阶段循环；每隔几天跑一次 `/improve-codebase-architecture` 做架构巡检。
5. 会话交接用 `/handoff`；复盘环境改进用 `/retro`。

## 注意事项/限制

- 每 agent 只装一种形态，避免技能重复；手动版需自己跟更新，插件版自动更新但文件不可直接改。
- `setup-matt-pocock-skills` 须每仓库跑一次，未配置前 engineering 技能的 issue tracker/标签/文档路径无从落地。
- 技能内容以仓库当前版本为准（README 的 Reference 为准绳）；单个技能的细节在仓库 `skills/` 目录下，用时查原文，不要凭本摘要编造参数。
- 与本机已有技能体系并存时注意命名/流程冲突，引入前先比对，不要整包覆盖。
