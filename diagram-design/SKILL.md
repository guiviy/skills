# Diagram Design — 编辑级图表技能

## 是什么

Diagram Design（https://github.com/cathrynlavery/diagram-design）是一个 Agent 技能：用一句话描述，Agent 直接画出编辑杂志风格的图表，输出一个双击就能打开的自包含 HTML + SVG 文件。52 种图表类型，MIT 协议，75k+ stars。

与 Mermaid / PlantUML / draw.io 的区别：不用手写语法、不用手拖形状，Agent 按 4px 网格排布，CI 检查重叠和裁切，风格统一为一套编辑级设计系统（无阴影、无 Mermaid 糙感），还能一键套上你自己网站 / 品牌的配色和字体。

## 什么时候用

- 给文档、 decks、汇报、复盘做架构图、流程图、时序图、象限图、甘特图、组织结构图等 52 种图表时。
- 已有 Mermaid、draw.io、Excalidraw、PlantUML 图想重画成统一品牌风格时（支持导入重绘）。
- 想让产出的图和自己的网站 / 品牌视觉一致时（onboarding 流程自动提取配色和字体）。
- 需要导出 PNG / SVG 交给别人用时。

不适合：需要交互式图表、实时数据的可视化（这是静态图）；照片级信息图（那是图片生成的工作）。

## 怎么安装

只存技能文件，不用现在装。给编码 Agent 用时，二选一：

**1. 通用安装（任何支持 Agent Skills 的宿主）**

- `npx skills add cathrynlavery/diagram-design`，按提示选宿主（Cursor、Claude Code、Codex、Qoder、Copilot、Gemini CLI、Cline、Windsurf、Amp 等）。
- 技能本体在 `skills/diagram-design/`，含 SKILL.md、references、assets、scripts。

**2. 插件市场（带斜杠命令和自动更新）**

- Claude Code：`/plugin marketplace add cathrynlavery/diagram-design`，再 `/plugin install diagram-design@diagram-design`；装完在 `/plugin` → Marketplaces 里给它开 Enable auto-update。
- Codex：`codex plugin marketplace add cathrynlavery/diagram-design`，再 `codex plugin add diagram-design@diagram-design`。
- GitHub Copilot：`copilot plugin marketplace add cathrynlavery/diagram-design`，再 `copilot plugin install diagram-design@diagram-design`。
- Pi：`pi install https://github.com/cathrynlavery/diagram-design`。
- 官方构建只来自这个仓库，其他同名 listing 是非官方拷贝。

## 核心用法

- **直接描述**：用自然语言提需求，例如「画我这个应用的架构图：前端、后端、数据库、Redis 缓存」「画个象限图，按影响和投入排 Q2 项目」「画个带 401 时 token 刷新的 bearer 认证时序图」。Agent 自己选类型、说明计划、写出一个 `.html` 文件。
- **品牌 onboarding**：第一次对 Agent 说「把 diagram-design 接入 https://yoursite.com」，它会抓取站点的配色和字体，此后所有图自动匹配该品牌；多客户时可分别保存 profile（`~/.diagram-design/profiles/`，更新不丢）。
- **四个调节钮**：导入、导出、配色、动效——按需调，不用每次都改整套风格。
- **导入重绘**：把现有的 Mermaid、draw.io、Excalidraw、PlantUML 文件交给 Agent，用 `/import-mermaid`、`/import-plantuml` 等命令重绘成统一风格。
- **导出**：`/export-diagram` 导出 PNG / SVG；`/doctor` 检查环境问题；`/profile` 管理品牌 profile。
- **无障碍默认开启**：对比度自动检查；字体可离线使用。

## 注意事项

- 输出是静态 HTML + SVG 单文件，打开即看；改图时让 Agent 再改，或直接改 SVG。
- Claude Desktop 上传技能 ZIP 有 200 个文件上限，整棵 `skills/diagram-design/` 不能直接导，需要先跑 `python3 scripts/build-claude-skill-zip.py` 打包。
- 用 `npx skills add` 装的是独立副本，不跟随市场自动更新；想跟更新用 `npx skills update diagram-design`，或改用插件市场安装。
- 自定义 style guide（改 `references/style-guide.md`）会被市场更新覆盖；要长期定制就用可编辑安装：clone 仓库后软链 `skills/diagram-design/` 到宿主的 skills 目录。
- 画之前先想清楚要表达的关系再选类型：层级用组织结构 / 树，流程用流程图 / 时序图，比较用象限 / 条形，时间用甘特 / 时间线；类型选错再好看也没用。
- 与 hallmark / impeccable 互补：hallmark 管页面整体质感，diagram-design 管图本身；做 deck 或长文档时两者可以叠加使用。

## 相关链接

- 仓库：https://github.com/cathrynlavery/diagram-design
- 官网：https://diagramdesign.dev
- 画廊：https://cathrynlavery.github.io （看 52 种类型的实际效果再决定用哪种）
