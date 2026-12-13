# OpenAI Notion Research Documentation — Muse 适配版

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/notion-research-documentation （2026-12-13 克隆核查仍存在）
- openai/skills 已 deprecated（未归档，最后提交 2026-06-23）；现行版已迁 https://github.com/openai/plugins 的 `plugins/notion/skills/notion-research-documentation`（插件 MIT，技能目录内 LICENSE 为 Notion Labs 的 MIT）。现行版差异：工具名由 `Notion:notion-search/notion-fetch` 改为 `Notion:search/fetch`，新增工具调用护栏（工具不存在不重试、单查询一调用、只 fetch Notion URL、建页须显式 parent+pages 数组、更新页字段形状），未连接时改为提示连接 Notion app 而非手动加 MCP。引用时以现行版工具名为准、方法论相同。
- 许可证：MIT（Copyright 2025 Notion Labs, Inc.）。

## 学了什么（自述提炼）
- 定位：在 Notion 工作区内做研究并产出带引用的结构化文档。五步：定向搜索找源（多结果先与用户确认范围）→ fetch 页面摘事实/指标/主张/约束/日期并记源 URL/ID → 按用途选格式 → 用对应模板建页 → 加内联引用与参考文献节、后续用 update-page 更新。
- 四种格式（reference/ 内 format+template 成对）：quick brief（200–400 词，时效/简单）、research summary（500–1000 词，默认）、comparison（800–1200 词，选项权衡）、comprehensive report（1500+ 词，正式/战略）；format-selection-guide 给决策树（比选项→comparison；时效简单→quick；正式→comprehensive；否则 summary）。
- reference/advanced-search.md：过滤器（created_date_range、created_by_user_ids 可叠加）、作用域（teamspace/page/database）、宽到窄、多查询并行、按时间段追演变；结果太多加过滤/收窄/抽样，太少放宽/换同义词；connected sources（Slack/Drive/GitHub/Jira）结果须标注来源类型。
- reference/citations.md：用 `<mention-page url=...>` 内联引用、文末 Sources 分主/辅/背景、数据与数据库引用、过期信息标注、引用一致性校验。
- examples/ 四个端到端样例（竞品分析、市场研究、技术调查、旅行规划）；evaluations/ 两个评测 JSON（基础研究、研究入数据库——后者要求先 fetch 数据库 schema、按 data_source_id 建页并填必填属性）。无脚本。

## 安全排查
- 密钥：无脚本、不读环境变量；原版靠 Notion MCP（https://mcp.notion.com/mcp）OAuth 登录，凭证不在技能内。绝不索要/填写 Notion Token。
- 外发/写操作：搜索与 fetch 是读；create-pages/update-page 是往用户工作区写文档，内容即研究合成结果——写前须用户确认范围与落点（原技能亦要求多结果时确认、放置位置咨询用户）。搜索可能触及 connected sources，引用前确认用户对源系统有访问权，不把无权内容转述进新文档扩散。
- 命令执行/下载：无。原版“未连接时手动 `codex mcp add`+改 config”的自助装配步骤 Muse 侧不照做（见适配）。
- 结论：方法论本身安全；风险在未确认就建页/更新、以及跨源引用扩散，写操作逐次确认。

## Muse 适配映射
- 更正任务前提：Muse 有 Notion 连接器（hosted MCP，工具名 notion-search/notion-fetch/notion-create-pages 等与原技能一致），但 2026-12-13 实查用户账号 `not_connected`——未启用。启用须用户本人走连接器 OAuth 授权（给 Connect Notion 链接），不索要 Token、不手动配 MCP。
- 未启用期间：只能做公开网页研究（browser 搜索/读公开页）+ 本地成稿（Markdown/artifact），不能读用户 Notion 私有页、不能代建 Notion 页；成稿可按四格式模板交付，用户自行贴入或启用连接器后再写入。
- 启用后：按连接器规矩先 status、list-tools/describe-tool 核参数形状，搜索→fetch→确认范围→建页，写前确认意图、写后 fetch 回读核标题/属性。

## 沙盒验收（2026-12-13）
- 只读验收：无脚本可跑；evaluations 两 JSON 解析通过；reference/examples 文件齐全（11 参考+4 样例）；连接器状态实查为 not_connected（未连第三方账号、未读用户数据）；现行 plugins 版与原版 diff 已核（工具名与护栏差异如上）。
