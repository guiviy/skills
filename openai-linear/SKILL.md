# OpenAI Linear — Muse 适配版（无连接器，未启用）

## 来源与现状
- 原址 https://github.com/openai/skills/tree/main/skills/.curated/linear 已不存在（openai/skills deprecated）；现行地址 https://github.com/openai/plugins/tree/main/plugins/linear 。
- 现行形态已变：不再是带 SKILL.md 的技能，而是 app-backed 插件（v5.0.1，无 bundled skills）：.mcp.json 指向 https://mcp.linear.app/mcp （HTTP + OAuth）、.app.json 应用 ID、plugin.json 元数据（license 字段 MIT）。
- 旧版技能（删除前快照）要点一并深读：Linear MCP 管 issues/projects/teams/documents/comments/cycles，先读后写、批量先讲分组、确认 team/project/ID 再调工具，场景含 sprint 规划、bug 分诊、文档审计、负载均衡、发布计划。

## 安全排查
- 密钥：仓库内无 Key/Token；鉴权走 OAuth（mcp.linear.app），凭证由宿主保管。
- 外发：所有读写经 Linear 官方 MCP 端点，数据进用户自己的 Linear workspace；批量改动/删除类操作须先确认范围。
- 命令/下载：现行插件无 scripts；旧版建议的 WSL + npx mcp-remote 方案会下载第三方包，Muse 侧不照搬。
- 写文件：无本地写文件。
- 结论：配置本身干净，风险在账号授权范围与批量写操作。

## Muse 适配映射
- 无 Linear 连接器，需用户账号，未启用。绝不索要/填写 API Key。
- 边界内可做：公开文档/网页只读查询（browser.search/open）；用户提供导出文件（CSV/JSON）后本地分析、起草 issue/PRD/周报文本供粘贴。
- 真接入路径（用户点头后）：按 custom_connector_setup 走 Linear 官方 MCP（https://mcp.linear.app/mcp）OAuth，或浏览器登录态操作；写操作逐项确认。

## 沙盒验收（2026-12-13，只读）
- .mcp.json / plugin.json 解析校验通过，端点为 Linear 官方域名；无脚本可跑。未登录、未调用任何 Linear 接口。
