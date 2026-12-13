# OpenAI Figma Implement Design — 设计稿转代码流程（Muse 适配）

核查日期：2026-12-13。来源：`openai/skills` 的 `skills/.curated/figma-implement-design`（仓库已 deprecated，指向 `openai/plugins`；现行对应物在 plugins 的 `plugins/figma`）。许可证**不是 Apache**：LICENSE.txt 写明受 Figma Developer Terms 约束、属 Beta，Figma 可随时修改/停用——引用其流程可以，整段复制分发前先想清楚条款。结构：只有 SKILL.md + agents/assets，**无 scripts/**，依赖 Figma MCP server。

## 学到的核心方法

七步固定流程，不跳步：

1. 解析 Figma URL（`figma.com/design/:fileKey/:fileName?node-id=1-2`）取 fileKey 与 nodeId；桌面版 MCP 可用当前选中节点代替 URL。
2. `get_design_context(fileKey, nodeId)` 取结构化上下文（Auto Layout、字体、颜色/token、组件变体、间距）；响应过大先 `get_metadata` 看节点图，再逐个子节点取。
3. `get_screenshot` 取视觉基准图，全程留作对照真源。
4. 下载 MCP 返回的素材（图/图标/SVG）；返回 localhost 素材源就原样用，不换图标包、不做占位图。
5. 翻译到项目惯例：MCP 输出（多为 React+Tailwind）只是表示法不是成品代码；换成项目自己的组件、token、路由与数据模式，复用已有组件不重造。
6. 追求 1:1 视觉一致：优先设计 token 不写死数值；token 与稿子冲突时以项目 token 为准、微调间距尺寸贴合视觉；守 WCAG。
7. 对照截图验收：布局/字体/颜色/交互态/响应式/素材/无障碍逐项过。
- 边界分工：改 Figma 画布本身用 figma-use 类技能；只做 Code Connect 映射、写设计系统规则各有专门技能——本技能只管「稿子→仓库代码」。

## 安全排查

- 无打包脚本、无环境变量读取；风险在 MCP 连接与素材下载：Figma MCP 需要用户 Figma 账号授权，授权范围应只给目标文件；设计上下文与截图会进入 agent 上下文，含未公开设计稿时注意别外发到无关服务。
- localhost 素材源只应指向本机 MCP 的 assets 端点；若返回的素材 URL 指向陌生外域，先核实再下载，下载的 SVG 按不可信文件处理（可含脚本），入库前检查。
- 生成代码照常走代码审查：不因为「来自设计稿」就跳过对链接、文案、埋点的核查。

## Muse 适配映射与分工

- Muse 目前**无 Figma 连接器/MCP**。映射分三档：
  1. 用户给公开可访问的 Figma 链接：用浏览器打开看稿（需用户登录态时由用户本人在浏览器里登录），截图作视觉基准；结构化 token 拿不到，靠截图 + 用户补充的标注/导出图手工还原，精度上限要事先说清。
  2. 用户导出素材包（PNG/SVG/CSS 变量/标注）发来：按第 5–7 步做 token 映射与 1:1 验收，这档最可靠。
  3. 真要 `get_design_context` 级别的结构化上下文：需用户账号/Key，未启用——要接 Figma MCP/REST API 时走 custom_connector_setup 流程、凭据进安全连接，不索要明文 token。
- 与已有技能分工：UI 审美与组件规范看 `ui-ux-pro-max`、`awesome-design-md`、`impeccable`；本文件只管「拿到稿子后怎么还原与验收」的流程。做网页成品仍走 artifact/前端常规路线。

## 验收（2026-12-13）

- 部分通过（只读验收）：SKILL.md 全文已读；用技能内示例 URL 自写解析校验，fileKey 与 nodeId 提取正确。无 Figma 账号/MCP，未实际取设计上下文或截图，未下载素材——真实还原精度未验。
