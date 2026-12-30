# affectUI — AI Agent 界面 React 组件库

来源：github.com/flohoeller/affectui（MIT，2026-12-31 核实 README）。官网 affectui.com。
注意帖子夸大：仓库免费项 75 个，其余 266 个组件/整屏/区块是 affectUI Pro（一次性付费、源码不在仓库）。别按「300+ 免费」规划。

## 是什么
- 给 AI Agent 产品用的 React 组件：run、工具调用卡、trace 瀑布、handoff、审批、上下文，外加常规输入/菜单/图表/整屏/插画/动效。
- 每项一个自包含 .tsx（样式内嵌），无 Tailwind、无 CSS 配置、无动画库依赖；React 19。
- 通过 shadcn registry 按项安装，源码归自己改；也有 MCP 让编码 Agent 直接装。

## 安装（只记录，未装）
```bash
npx shadcn@latest add https://www.affectui.com/r/reaction-bar.json
```
需 React 19 项目（Next/Vite/Remix 均可），shadcn CLI 需 `@/*` 别名。

## 适用与适配
- 适合：以后做 Agent 仪表盘、任务/工具调用可视化、审批流页面；aivorka 站若加「Agent 运行状态」页可借它的信息架构。
- Muse Space 单文件 HTML：不能直接用（React 19 + tsx）。借鉴其组件设计（工具调用一行折叠、状态色、计时）用原生 HTML/CSS 复刻；真要引入须先有 React 构建链，为单个组件不值得。
- 羊毛情报局：基本用不上，最多借「决策收件箱」式卡片布局灵感。
- Pro 项不要抄源码（不在仓库、付费授权）；免费 75 项 MIT 可用改。
