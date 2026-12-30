# NumberFlow — 数字滚动动画组件

来源：github.com/barvian/number-flow（MIT，2026-12-31 核实）。文档 number-flow.barvian.me。
React/Vue/Svelte/原生 TS-JS 四版，npm 包 number-flow（React 版 @number-flow/react）。

## 是什么
- 数字变化时逐位滚动翻牌的动画组件，处理千分位、货币、小数、趋势箭头，基于 Web Animations，尊重 reduced-motion。
- 典型场景：价格、余额、积分、倒计时、统计数字变化。

## 安装与用法（只记录，未装）
```bash
npm install @number-flow/react   # React 版；原生版 npm install number-flow
```
```jsx
import NumberFlow from '@number-flow/react'
<NumberFlow value={1234.56} format={{ style: 'currency', currency: 'CNY' }} />
```
改 value 即自动滚动到新值；`trend`、`prefix/suffix`、`animated` 等 props 见文档站。

## 适用与适配
- 羊毛情报局最对症：本班新增条数、倒计时、价格/积分变化做滚动动画；aivorka 站统计数字同理。
- Muse Space 单文件 HTML：有原生版（Web Component 风格），可经 CDN ESM 引入 `number-flow`；但 Space 离线/稳定性优先时，原生 JS 自己写逐位滚动（transform translateY + transition）约 40 行可替代，且不依赖外网。先原生实现，效果不够再引 CDN。
- 与 transitions-dev 的 Number pop-in 分工：整段数字翻牌用本库思路，单个数字弹出用 transitions-dev 片段。
