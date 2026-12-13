# UI/UX Pro Max — 设计系统生成技能

来源：github.com/nextlevelbuilder/ui-ux-pro-max-skill（2026-12-13 核实）。给编码 Agent 的设计情报库 + 推理引擎：输入产品类型和需求，生成一整套可落地的设计系统。本技能只记录用法，未安装其 CLI。

## 数据规模（仓库 v2.0 自述）

- 80 个可搜索 UI 风格（51 个 active 参与常规推荐，29 个 supplemental 只在明确点名变体时出现）：玻璃拟态、粘土拟态、极简、粗野主义、新拟态、Bento、暗色、AI 原生等。
- 194 套配色与 194 类产品一一对应；74 组字体搭配（带 Google Fonts 导入）；25 种图表类型建议；34 种落地页模式。
- 141 条 UX 准则：最佳实践、反模式、无障碍、弹性文本布局、表单错误处理等。
- 194 条行业推理规则：按行业生成设计系统（模式、风格、配色、字体、效果、要避开的反模式、交付前检查单）。
- 22 个技术栈的专项准则：React/Next.js/shadcn、Vue/Nuxt、Svelte、Astro、Angular、Laravel、SwiftUI、Jetpack Compose、React Native、Flutter、HTML+Tailwind、Three.js 及多个桌面栈。

## 核心工作流

1. 先生成设计系统再写代码：用其 search.py 以产品描述为查询加 `--design-system`，可输出 ASCII/Markdown，可导出 design tokens（`--tokens dtcg|css`）。
2. 分域搜索补细节：`--domain style|typography|chart|ux|icons|product`，`--stack <栈名>` 查栈内准则，`--rtl=full|partial` 筛 RTL 兼容风格。
3. 持久化：生成结果存 `design-system/<项目>/MASTER.md`，页面级差异写 override 文件，跨会话按“主系统 + 覆盖”分层读取；tokens 只在 master 层。
4. 给已有应用换主题时先审计：找出写死的颜色/间距，映射到语义 token 后逐组件替换，不另起一套平行主题；验对比度、键盘焦点、响应式与深浅色。
5. 安装路线（仅记录，未执行）：Claude Marketplace 插件、GitHub CLI `gh skill install`，或 npm 包 `ui-ux-pro-max-cli` 提供 `uipro init --ai <助手名>`；旧包名 uipro-cli 已过时不要用。仓库版是免费基础版，品牌识别/Logo/资产生成等在付费 Premium 里——不为它付费。

## 与已有设计技能的区别

- hallmark：反 AI 味的审美门禁（材质主题、真照片、三档检查），管“不像 AI 生成的”。
- impeccable：24 个动词命令改设计 + 62 条确定性规则检测器，管“改与审”。
- awesome-design-md：现成大牌品牌的 DESIGN.md 拿来套，管“像某个品牌”。
- ui-ux-pro-max：按行业推理从零生成整套系统，管“这个品类该长什么样”。四者可串联：先用它定系统，hallmark/impeccable 做交付前检查。

## 限制与注意事项

- 生成的配色/风格是建议不是保证：对比度、无障碍、窄屏文本溢出必须实测，仓库自己的检查单也要求逐项验（如图标用 SVG 不用 emoji、可点元素有指针与焦点态、动效尊重 reduced-motion）。
- 数据是静态目录，流行风格会过时；引用时看仓库更新时间。
- 适合给 aivorka.com 这类站点或新页面定视觉系统时查行业规则，不替代用户已定的品牌口径（量子粒子主题等已定方案优先）。
