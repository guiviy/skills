# OpenAI Notion Spec to Implementation — Muse 适配版（需账号，未启用）

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/notion-spec-to-implementation （2026-12-13 全量克隆核查仍存在）
- openai/skills 已 deprecated（2026-06-22 提交 778b0e6），现行版在 https://github.com/openai/plugins 的 `plugins/notion/skills/notion-spec-to-implementation`；新版改用 `Notion:search`/`Notion:fetch` 命名并新增工具护栏、连接引导改为启用 bundled Notion app（旧版是 `codex mcp add notion` + OAuth）。
- 许可证：MIT（Copyright 2025 Notion Labs, Inc.，技能目录内 LICENSE.txt）。

## 学了什么（自述提炼）
- 五步：Notion 搜索定位规格（多命中先问用户）并抓取 → 按 reference/spec-parsing.md 解析需求/验收标准/约束/优先级，缺口先写 clarifications 块 → 选计划深度（简单改动 quick 模板、多阶段/迁移 standard 模板）建计划页（概览、规格链接、需求摘要、阶段、依赖/风险、成功标准）→ 找任务库确认 schema 后建任务（1–2 天粒度，含背景/目标/验收/依赖/资源，属性含状态/优先级/与规格+计划的关系/截止/估点/负责人）→ 规格↔计划↔任务互链，可选在规格页追加 Implementation 小节 → 按 progress-tracking 节奏更新、里程碑收尾模板。
- 工具护栏（新版）：工具 not found 整任务停用；一查询一字面串、不用 or 拼接；fetch 只收 Notion URL/ID；建页显式 parent+pages，任务库先 fetch 取 `collection://` data_source_id；改页先读现文，update_content/update_properties 两字段都带（空的那个给 `{}`/`[]`）。
- 附 examples/ 3 个走查（API 功能、数据库迁移、UI 组件）与 evaluations/ 2 个用例。无 scripts/，纯指令+模板。

## 安全排查
- 密钥：不读环境变量/API Key；依赖宿主 Notion MCP 的 OAuth 会话（mcp.notion.com），技能本身不接触凭证。
- 外发：把规格内容转写进用户自己的 Notion 计划/任务页，属账号内读写；规格可能含商业敏感信息，启用前确认工作区范围。
- 命令/下载/写文件：无脚本、无任意命令、无本地写文件；写操作仅限 Notion 建页/建任务/改页。
- 危险点：批量建任务、回写规格页是对外可见写操作，Muse 侧先出计划草稿经用户确认再写；不自行发起 OAuth 登录。
- 结论：无密钥与代码执行风险，主要风险是未经确认的 Notion 批量写操作。

## Muse 适配映射
- 无 Notion 连接器，需用户账号，未启用：不能直接读规格或建任务库条目。
- 等价部分：`knowledge_organization` 技能整理规格材料，计划/任务落本地 Markdown 或 Google Docs（连接器已连）/目标与跟踪系统；规格由用户提供（粘贴/文件/公开链接）。
- 浏览器边界：公开 Notion 页可用 browser.open 读文本；登录态操作需用户自理或未来接连接器，不代登录。
- 可借用：解析前先列 clarifications、quick/standard 计划分级、任务 1–2 天粒度与验收标准必填、产物互链、进度/里程碑模板。

## 沙盒验收（2026-12-13）
- 只读：克隆 openai/skills（全量）与 openai/plugins 到 /tmp 深读并 diff 新旧版；evaluations/*.json 全部 json 解析通过。
- 公开可达：developers.notion.com 返回 308（可达）；mcp.notion.com/mcp 无凭证返回 401，符合预期，未登录、未连账号。
