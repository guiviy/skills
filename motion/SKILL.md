# Motion — React/JS/Vue 动效库（原 Framer Motion）

来源：github.com/motiondivision/motion（MIT，2026-12-13 核实）。短链 t.co/HSr1qr2bZi 只跳到组织页 `github.com/motiondivision`，按任务名推定为其主仓库 motion（即原 Framer Motion 独立后的 Motion，官网 motion.dev）。

## 是什么

- 现代网页动效库：React（`motion/react`）、原生 JS、Vue（`motion-v`）三套包；混合引擎（JS + 浏览器原生 API）主打 120fps、GPU 加速、体积小可 tree-shake。
- 能力面：弹簧物理、手势（拖拽/悬停/点击）、布局动画（layout transitions）、滚动联动、时间线 animate()。
- 官方有 450+ 示例；Motion+ 是付费层（示例源码、Motion UI、性能审计等），核心库 MIT 免费。

## 落到他的视频工作流

- 网页动效录制成片：产品落地页式片头、功能列表逐条弹入、数字滚动、卡片翻转——用 Motion 写页面，逐帧驱动/录制成 1280×720 段，拼到 Muse 片段前后。
- 字卡与字幕动效：弹簧入场比线性缓动更"活"，适合口播视频的关键词弹出；但成片字幕仍优先 ffmpeg-skill 烧录，Motion 只做设计性字卡。
- 与 GSAP 的取舍：React 项目、组件级动效、布局动画选 Motion；复杂时间线编排、SVG 变形、与框架无关的页面选 GSAP。两者别在同一页面混用管同一元素。

## 用法要点

```bash
npm install motion        # React/JS；Vue 用 npm install motion-v（只写不装）
```

```jsx
import { motion } from "motion/react";
export const Card = () => (
  <motion.div
    initial={{ opacity: 0, y: 40, scale: 0.96 }}
    animate={{ opacity: 1, y: 0, scale: 1 }}
    transition={{ type: "spring", stiffness: 260, damping: 24 }}
  >标题</motion.div>
);
```

- 原生 JS：`import { animate, scroll } from "motion"`，`animate(el, { x: 100 }, { duration: 0.6 })`。
- 出片要确定性：不要靠实时 rAF 录屏碰运气；用固定步长推进动画时间（或录制后抽帧校验），导出 PNG 序列再 ffmpeg 合段。弹簧参数先在浏览器里调好再录。
- 官方 Agent skill：`npx motion-ai`（免费 MIT）可给编码 Agent 装 /motion 技能与 MCP——要用时再装，本次未装。

## 安装前提与成本

- 核心免费 MIT，Node/npm 项目即可；Motion+ 示例与 UI 源码付费，不买也能用核心库做全部动效，引用其付费示例代码前确认授权。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
