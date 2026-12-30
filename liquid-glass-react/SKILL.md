# Liquid Glass React — 苹果液态玻璃效果

来源：github.com/rdev/liquid-glass-react（MIT，2026-12-31 核实 README 与 LICENSE）。演示 liquid-glass.maxrovensky.com。

## 是什么
- 复刻 Apple Liquid Glass：边缘弯折折射、色散、磨砂、弹性形变、高光随背景光走；可包任意子元素做卡片/按钮。
- 核心 props：displacementScale（折射强度，默认70）、blurAmount、saturation、aberrationIntensity（色散）、elasticity（弹性）、cornerRadius、mode（standard/polar/prominent/shader，shader 最准但最不稳）、mouseContainer（让玻璃响应大容器内的鼠标）。

## 安装与用法（只记录，未装）
```bash
npm install liquid-glass-react
```
```jsx
import LiquidGlass from 'liquid-glass-react'
<LiquidGlass displacementScale={64} blurAmount={0.1} elasticity={0.35} cornerRadius={100} padding="8px 16px">
  <span>Click Me</span>
</LiquidGlass>
```

## 适用与适配
- 限制：Safari/Firefox 只部分支持（折射位移不可见）；效果靠 SVG 位移滤镜，性能开销大，满屏用会卡。
- aivorka 站：导航栏/主按钮一处点缀可用，前提是站点转 React；现 Worker 单文件站不值得为它引 React。
- Muse Space 单文件 HTML：原生替代是 backdrop-filter: blur + saturate + 半透明边框高光（毛玻璃），没有真折射但全浏览器可用、性能稳；SVG feDisplacementMap 可做近似折射，慎用。
- 羊毛情报局：不建议，信息密度优先，玻璃效果伤可读性。
