# React Bits — 动态文字与背景组件库

来源：github.com/DavidHDev/react-bits（MIT + Commons Clause，2026-12-31 核实）。官网 reactbits.dev。
220+ 免费动画组件：文字动画33、动画效果39、组件48、微交互34、背景67；每件有 JS/TS × CSS/Tailwind 四种风味。Pro 版（付费）加营销区块、整站模板与 MCP。

## 是什么
- 主打「让人记住」的视觉效果：SplitText 拆字入场、打字机、滚动显现、粒子/流体/着色器背景、光标特效、发光边框、画廊等。
- shadcn CLI 按件安装，源码进自己项目改。

## 安装（只记录，未装）
```bash
npx shadcn@latest add @react-bits/SplitText-TS-TW   # 后缀选 JS/TS + CSS/TW
```
前提 React 项目；部分背景组件依赖 three/ogl 等，装前看组件页依赖。

## 许可注意
- MIT + Commons Clause：可用在自己产品/网站（含商用），但不能把组件本身打包出售或再分发成竞品库。给 aivorka/羊毛站用没问题，别做成组件包卖。

## 适用与适配
- aivorka 站首页最对症：hero 拆字标题、动态背景、发光卡片，借清单挑效果。
- Muse Space 单文件 HTML：不能直装；文字拆分入场、渐变/粒子背景可用原生 CSS/JS/Canvas 复刻，着色器背景可内嵌 WebGL 片段。挑效果时优先选能原生复刻的。
- 羊毛情报局：只借 S 级卡片的发光/闪光边框思路，背景特效会伤信息可读性与性能，不上。
- 与 magicui 分工：magicui 偏落地页结构组件，react-bits 偏单点视觉特效与背景；同一页别堆两个库的特效。
