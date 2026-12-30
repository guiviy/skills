# Magic UI — 微交互/落地页动效组件库

来源：github.com/magicuidesign/magicui（MIT，2026-12-31 核实）。官网 magicui.design。
shadcn 风格：组件源码拷进自己项目（React + Tailwind + Motion），不是黑盒依赖。

## 是什么
- 面向「设计工程师」的落地页动效组件：bento 网格、跑马灯、闪光边框、粒子、文字渐变/打字、地球仪、终端、Dock 等微交互。
- 官方提供 MCP Server 与 Agent Skill（仓库 skills/magic-ui）及 llms.txt，方便编码 Agent 选组件。

## 安装（只记录，未装）
```bash
npx shadcn@latest add @magicui/<组件名>
```
前提：React + Tailwind + shadcn 项目；逐个组件按文档页命令装。

## 适用与适配
- aivorka 站最对症：首页 hero、功能 bento、跑马灯、闪光按钮这类营销页动效，借它的组件清单与参数当设计参考。
- Muse Space 单文件 HTML：不能直接装（React/Tailwind 构建链）。做法是挑中某个效果后用原生 CSS/JS 复刻（跑马灯、闪光边框、渐变文字都纯 CSS 可做）；不要为一个效果引入整套 React。
- 羊毛情报局：卡片闪光边框给 S 级福利、跑马灯给公告条可借鉴，原生复刻即可。
- MIT 可商用改；组件源码进项目后自己维护，升级靠重新拷。
