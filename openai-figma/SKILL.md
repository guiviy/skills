# OpenAI Figma — Muse 适配版（无连接器，未启用）

## 来源与现状
- 原址 https://github.com/openai/skills/tree/main/skills/.curated/figma 已不存在（openai/skills deprecated）；现行地址 https://github.com/openai/plugins/tree/main/plugins/figma 。
- 现行形态：Figma 官方插件包，12 个技能（figma-use、figma-design-to-code、figma-generate-design、figma-generate-library、figma-code-connect、figma-create-new-file、figma-generate-diagram、figma-implement-motion、figma-swiftui、figma-use-figjam/-motion/-slides）+ agents/commands/hooks；.mcp.json 指向 https://mcp.figma.com/mcp （HTTP + OAuth）。
- 许可证：非开源——受 Figma Developer Terms 约束且为 Beta，Figma 可随时改/停（LICENSE.txt 明示）。只提炼方法，不复制原文/脚本进技能库。

## 学了什么（要点，自述提炼）
- 双向工作流：设计→代码（get_design_context 取上下文+截图、Code Connect 把组件映射到代码片段、生成项目级 design system rules）与代码→设计（use_figma 在画布建屏/建设计系统库、变量/token、组件变体、图表、FigJam/Slides/Motion/SwiftUI 专项）。
- 纪律：多个技能是对应 MCP 工具的强制前置（先加载技能再调工具）；use_figma 写插件 API 式 JS（顶层 await + return 回传、增量小步、每步验证）；设计系统先变量地基后组件、token 绑定、文档页、校验与孤儿清理。
- scripts/ 8 个 JS 是 figma-generate-library 的画布内函数（建变量集/语义 token/组件变体/文档页、绑定变量、查结构、校验、按 ID 清理），运行在 Figma 插件沙盒而非本地 Node；hooks.json 的 PostToolUse 脚本只 echo 一句提醒。

## 安全排查
- 密钥：无 Key/Token，OAuth 由宿主保管；端点为 Figma 官方 mcp.figma.com。
- 外发/写：设计内容经 MCP 进用户 Figma 文件；use_figma 可创建/修改/删除节点（cleanupOrphans 按记录 ID remove 节点/变量/集合）——破坏性操作须先确认 ID 清单与文件副本。
- 命令/下载：本地无任意命令（hook 仅 echo）；JS 脚本无 fetch/fs/env，纯 Figma API。
- 结论：本地风险低，主要风险是误改/误删用户设计文件与 Beta 条款变动。

## Muse 适配映射
- 无 Figma 连接器，需用户账号，未启用。绝不索要/填写 Token。
- 边界内可做：公开 Figma 链接/文档只读查看、据截图做设计走查、把设计稿（用户导出图/规格）翻成前端代码、起草 design token/组件清单。
- 真接入路径（用户点头后）：custom_connector_setup 接 Figma 官方 MCP OAuth，或浏览器登录态操作；写画布前先确认文件与范围。

## 沙盒验收（2026-12-13，只读）
- .mcp.json 解析通过（官方端点）；hook 脚本 bash -n 通过；8 个库脚本 node --check 全部通过（仅语法，未在 Figma 内运行）。未登录、未调用 Figma 接口。
