# bezier-easing — 三次贝塞尔缓动函数

来源：github.com/gre/bezier-easing（MIT，2026-12-31 核实）。微型库，Firefox/Chrome 的 CSS transition-timing-function 实现移植，牛顿法+二分+采样求解，快且准。Motion、React Native、Lottie 等都在用它的移植版。

## 是什么 / API
```js
import BezierEasing from 'bezier-easing'
const easing = BezierEasing(0.42, 0, 0.58, 1)  // 等价 CSS cubic-bezier(0.42,0,0.58,1)
easing(0.5)  // 输入进度 x∈[0,1]，输出缓动后 y；x 越界自动钳制
```
安装（只记录，未装）：`npm install bezier-easing`。

## 适用与适配
- 什么时候需要它：CSS 动画直接写 cubic-bezier() 就够，不用库；JS 驱动动画（rAF 补间、Canvas、数字滚动、自定义手势）需要把 CSS 同款曲线算成函数时用它，保证 JS 动画与 CSS 动画手感一致。
- Muse Space 单文件 HTML：算法本身几十行，需要时把求解函数内嵌进页面（注明 MIT 出处），不引 CDN、不加依赖。这是最适合单文件的一个。
- 羊毛情报局/aivorka：卡片入场、倒计时数字滚动、抽屉开关的 JS 补间统一用一条曲线（如 0.22,1,0.36,1 的 easeOutExpo 感），全站手感一致；与 transitions-dev 的 motion tokens 配合，tokens 定曲线、本函数负责算。
- 常用曲线：easeOut (0,0,0.58,1)、easeInOut (0.42,0,0.58,1)、快出慢停 (0.16,1,0.3,1)。
