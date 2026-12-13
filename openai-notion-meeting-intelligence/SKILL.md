# OpenAI Notion Meeting Intelligence — Muse 适配版（需账号，未启用）

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/notion-meeting-intelligence （2026-12-13 全量克隆核查仍存在）
- openai/skills 已 deprecated（2026-06-22 提交 778b0e6），现行版在 https://github.com/openai/plugins 的 `plugins/notion/skills/notion-meeting-intelligence`；新版改用 `Notion:search`/`Notion:fetch` 命名并新增工具护栏、连接引导改为启用 bundled Notion app（旧版是 `codex mcp add notion --url https://mcp.notion.com/mcp` + OAuth 登录）。
- 许可证：MIT（Copyright 2025 Notion Labs, Inc.，技能目录内 LICENSE.txt）。

## 学了什么（自述提炼）
- 五步：确认目标/参会人/时间/待决策事项 → Notion 搜索+抓取旧笔记、规格、OKR、决策 → 按类型选模板（status/decision/planning/retro/1:1/brainstorming，reference/ 有选型指南+6 模板）→ 在 Notion 建议程/pre-read 页（嵌来源链接、每项 owner+timebox）→ 补行业研究（引用链接、事实与观点分离）并随变化更新页面。
- 工具护栏（新版）：某 MCP 工具报 not found 就整任务停用不重试；一次搜索一个字面查询、带 `filters: {}`；fetch 只接受 Notion 页/数据库/数据源 URL；建页须显式 parent+pages 数组；查数据库用 `collection://` URL 作表名；改页先 fetch 现文，update_content 配 `properties: {}`、update_properties 配 `content_updates: []`，不臆造命令。
- 附 examples/ 4 个端到端示例（高管评审、项目决策、sprint 规划、客户会）与 evaluations/ 2 个评测用例。无 scripts/，纯指令+模板。

## 安全排查
- 密钥：不读环境变量/API Key；依赖宿主 Notion MCP 的 OAuth 会话（mcp.notion.com），技能本身不接触凭证。
- 外发：会把会议上下文写进用户自己的 Notion 工作区，并可能把 Notion 内容带入对话/研究补充——属账号内读写，启用前须用户确认工作区与页面范围。
- 命令/下载/写文件：无脚本、无任意命令、无本地写文件；写操作仅限 Notion 页创建/更新与任务库建条目。
- 危险点：自动建页/改页/建任务是对外可见的写操作，Muse 侧须先给草稿经用户确认再写；不自行发起 OAuth 登录。
- 结论：无密钥与代码执行风险，主要风险是未经确认的 Notion 写操作。

## Muse 适配映射
- 无 Notion 连接器，需用户账号，未启用：不能直接搜/读/写其 Notion。
- 等价部分：`meeting_follow_up` 技能（会议纪要→决策/行动项/ recap）+ `knowledge_organization` 技能（笔记整理）覆盖模板化议程、决策记录、行动项拆分；材料由用户提供（粘贴/文件/公开链接）或从 Muse 记忆、Google Docs/Drive 连接器取。
- 浏览器边界：公开 Notion 页可用 browser.open 读文本；登录态 Notion 操作需用户在浏览器自理或未来接连接器，不代登录。
- 可借用：六类会议模板选型、owner+timebox+预期产出、研究引用与事实/观点分离、改页前先读现文。

## 沙盒验收（2026-12-13）
- 只读：克隆 openai/skills（全量）与 openai/plugins 到 /tmp 深读并 diff 新旧版；evaluations/*.json 全部 json 解析通过。
- 公开可达：developers.notion.com 返回 308（可达）；mcp.notion.com/mcp 无凭证返回 401，符合预期，未登录、未连账号。
