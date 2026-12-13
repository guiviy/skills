# GSAP — 高性能 JS 动效与时间线（现全免费含插件）

来源：github.com/greensock/GSAP（2026-12-13 核实）。短链精确跳转此仓库。重要变化：README 明示自 Webflow 收购后 GSAP **100% 免费，包括全部 bonus 插件**（SplitText、MorphSVG 等原俱乐部付费插件）；旧印象"俱乐部插件要付费"已过时，商用前仍建议瞄一眼 gsap.com 的现行 license 条款。

## 是什么

- 框架无关的 JS 动效库，零依赖：动 CSS、SVG、Canvas、任意 JS 对象属性；强在时间线编排（timeline 的位置参数、标签、嵌套）、缓动库、浏览器兼容兜底。
- 插件生态：ScrollTrigger（滚动驱动）、SplitText（逐字/逐行）、MorphSVG（SVG 变形）、Flip（布局过渡）、Draggable、MotionPath 等，现均可免费获取。

## 落到他的视频工作流

- 首选的"网页动效成片"引擎：片头字卡逐字入场（SplitText）、图标变形转场（MorphSVG）、数据图表生长、流程图连线——时间线可 `seek()` 到任意时刻，天然适合逐帧确定性捕获，比实时录屏可靠。
- 10 秒段编排：一条 timeline 对应一个段，`tl.seek(f/fps)` 逐帧截图→PNG 序列→ffmpeg 合段，再与 Muse 片段拼接。
- 与 Motion 分工：GSAP 管复杂时间线/SVG/框架无关页面；Motion 管 React 组件级与布局动画。同一段只用一个。

## 用法要点

```bash
npm install gsap   # 或 CDN；只写不装
```

```js
import gsap from "gsap";
import SplitText from "gsap/SplitText";
gsap.registerPlugin(SplitText);

const tl = gsap.timeline({ paused: true });
tl.from(".title .char", { y: 60, opacity: 0, stagger: 0.04, ease: "back.out(1.7)", duration: 0.6 })
  .to(".bar", { scaleX: 1, duration: 0.8, ease: "power3.inOut" }, "-=0.2");
// 逐帧捕获：fps=30 时第 f 帧
// tl.seek(f / 30); 截图画布/DOM
```

- 缓动先查 motion-design-skill 的表再选，别全程 `power1` 匀速感。
- DOM 截图用无头浏览器逐帧截；纯 Canvas/SVG 场景可直接导出画布。捕获分辨率直接设 1280×720（或 2x 超采样再缩）。

## 安装前提与成本

- 免费（含插件），npm/CDN 即用；成本边界只剩：确认现行 license 对商用/再分发的表述、以及不要把 GSAP 本体打包转售之类的常规限制。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
