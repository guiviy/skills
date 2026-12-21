# Claude Code Best Practice（最佳实践总汇）

一句话：把 Claude Code 的概念、工作流、技能/代理集合与 84 条技巧汇成一门「课程式」参考仓库，从 vibe coding 走向 agentic engineering；是参考资料，不是可直接装的工作流或技能包。

官方仓库：https://github.com/shanraisshan/claude-code-best-practice
许可：MIT License（仓库根目录有 LICENSE，GitHub 页面标注 MIT，2026-12-21 核查）。
说明：这是社区作者 shanraisshan 维护的汇编，不是 Anthropic 官方仓库；其中概念条目链接到官方文档 code.claude.com，技巧多引自 Claude 团队成员与社区的公开帖子（README 注明每条 tip 都有来源）。

## 什么时候用

- 学/查 Claude Code 的原语怎么组合：subagents、commands、skills、hooks、MCP、plugins、settings、memory、checkpointing、sessions、context 管理等。
- 想给自己的项目重构 CLAUDE.md / .claude/rules、或挑一套开发工作流方法论时，先来这里对照。
- 找现成的技能集合、代理集合、跨模型工作流（Claude + Codex/Gemini 等）入口时。
- 不适合：指望 clone 下来直接当生产工作流跑——README 明确说「Read this repo as a course, not as a workflow or skill」；也不替代官方文档，条目细节以 code.claude.com 为准。

## 仓库结构（README，2026-12-21 核查）

- 概念表（CONCEPTS）：每个特性给出官方文档链接与落点路径，如 Subagents → `.claude/agents/<name>.md`、Commands → `.claude/commands/<name>.md`、Skills → `.claude/skills/<name>/SKILL.md`、Hooks → `.claude/hooks/`、MCP → `.claude/settings.json` / `.mcp.json`、Memory → `CLAUDE.md`、`AGENTS.md`、`.claude/rules/` 等；另有 Hot 子表（Ultrareview、Auto Mode、Agent Teams、Dynamic Workflows、Routines 等较新/ beta 特性，标注 beta 的勿当稳定功能）。
- 编排工作流示例：Command → Agent → Skill 模式，示例命令 `/weather-orchestrator`（在 Claude Code 里先运行 `claude` 再输该命令），实现细节在 `orchestration-workflow/`。
- 开发工作流对照表：Matt Pocock Skills、Superpowers、Everything Claude Code、Spec Kit、gstack、agent-skills、OpenSpec、Get Shit Done、BMAD-METHOD、oh-my-claudecode、Compound Engineering、HumanLayer 等，并指出各家都收敛到 Research → Plan → Execute → Review → Ship；表里含各工作流的 agent/command/skill 数量。星数等数字随时间变，引用前重新核对。
- 跨模型工作流：三种机制——Plugin（别家 CLI 在 Claude Code 内跑，如 `/codex:review`）、MCP（把别家模型当工具调）、Router（换 API endpoint）；方法论示例为双终端「Plan in Claude, QA-Review in Codex」。
- 技能集合与代理集合索引：按星数排序的 curated 列表（如 anthropics/skills、wshobson/agents 等），只是索引，内容在各原仓库。
- Tips and Tricks 共 84 条，按 Prompting、Planning、Context、Session、CLAUDE.md + .claude/rules、Agents、Commands、Skills、Hooks、Workflows、Advanced、Git/PR、Debugging、Utilities、Daily、Usage/Limits 分组。
- 其他目录：`best-practice/`、`implementation/`（如 Agent Teams 的实现）、`development-workflows/`、`agent-teams/`、`tutorial/`、`reports/`、`tips/`、`videos/`、`changelog/`；根目录含 `.claude/`、`.codex/`、`.mcp.json`、`CLAUDE.md`。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

- README 未给出安装命令，也不需要安装：定位是读的课程/参考。不要照搬仓库里的 `.claude/` 配置、hooks、`.mcp.json` 到用户项目里直接启用。
- 想试编排示例，README 的路径是 clone 后在 Claude Code 里运行 `claude` 再输 `/weather-orchestrator`；这会执行仓库内的 command/agent/skill，须用户确认、且先审 `.claude/` 与 hooks 内容后再跑。
- 表中索引的第三方工作流/技能集合各有自己的安装方式，README 未逐项给出；要用哪个，先去其官方仓库核对，且须用户确认后才装，不自行执行其中的安装指令。

## 核心用法（README 的 How to Use 提炼）

1. 当课程读，不当工作流/技能装；先学原语（agents、commands、skills、hooks），再组装自己的工作流，别把 Claude 当聊天机器人用。
2. 用 `/weather-orchestrator` 看一遍完整的 command → agent → skill 链路，当作从 planning 到 shipping 的模板。
3. 进阶主题看 Hot 子表及其 implementation（如 Ralph Wiggum loop 是可 clone 的完整示例仓库）。
4. 把 tips 段落指给自己项目里的 Claude，让它据此提 CLAUDE.md 等文件的修改建议；技巧来源已标注，可回溯原帖。
5. 挑工作流时对照开发工作流表：看它走 Research → Plan → Execute → Review → Ship 的哪几步、带多少 agent/command/skill，再决定是否引入——不要整包照单全收。

## 注意事项/限制

- 非官方汇编：概念与命令以 code.claude.com 官方文档为准；README 里 beta 标注的特性（Channels、Agent Teams、Routines 等）可能变更或下线。
- 数字易过期：星数、tips 条数（核查时 84）、集合规模都会变，引用前重新核对，不要把 README 的表当实时数据。
- 技巧是经验帖汇编（含社区来源），不是官方保证；如 context rot 的 token 阈值、CLAUDE.md 行数建议等，属经验值，按自己项目验证。
- 仓库自带 `.claude/`、hooks、`.mcp.json` 等可执行配置：clone 阅读可以，启用前逐项审，尤其 hooks 与 MCP server 的来源与权限。
- 跨模型 Router 类工具会把 API 请求转到第三方 provider：涉及 Key 与数据去向，未经用户确认不配置、不填 Key。
