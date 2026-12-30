# Animate UI — 给 shadcn/Radix 原语加动画

来源：github.com/imskyleen/animate-ui（MIT + Commons Clause，2026-12-31 核实）。官网 animate-ui.com。
定位：Radix UI / Base UI / React Aria 的动画版原语，基于 Motion；换 import 即给已有 shadcn/ui 组件加上开关/展开动画，组件 API 不变。

## 是什么
- 手风琴、对话框、下拉、开关、标签页等基础组件的进出场动画做成即插即用原语。
- CLI 一条命令把已装的 shadcn 组件全部动画化。

## 安装（只记录，未装）
```bash
npx @animate-ui/cli@latest animate all
```
或手动换 import：
```tsx
import { Accordion as AccordionPrimitive } from '@animate-ui/react/primitives/radix-ui'
```
前提：React + shadcn/ui + Radix/Base UI 项目。

## 许可注意
- MIT + Commons Clause：可用在任何应用/网站（含商用），不能出售或再分发组件本身。

## 适用与适配
- 只对已有 shadcn/Radix 的 React 项目有价值；aivorka 站与羊毛情报局现在都不是这个栈，暂时用不上，留作以后建 React 后台/产品页时用。
- Muse Space 单文件 HTML：不能用；开关/手风琴动画原生 CSS（grid-template-rows 过渡、details 元素、transform）即可复刻，配合 bezier-easing 统一曲线。
- 与 transitions-dev 分工：transitions-dev 给任意项目的 CSS/React 片段与动效规范，animate-ui 专攻 shadcn 原语层；非 shadcn 项目优先 transitions-dev。
