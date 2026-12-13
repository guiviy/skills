# Tweakpane — 参数调校面板（动效/3D 调参神器）

来源：github.com/cocopon/tweakpane（MIT，2026-12-13 核实，文档 tweakpane.github.io）。短链跳转被截断为 `github.com/cocopon/tweakp`，按任务名核对为此仓库。dat.GUI 的现代继任者。

## 是什么

- 紧凑的参数面板库：把 JS 对象的数值/布尔/颜色/字符串/2D-4D 点绑定成滑杆、开关、取色器等控件，实时改、实时看；只读 monitor 绑定可看 FPS/数值曲线。
- 零依赖、设计干净、可扩展（插件生态：颜色、曲线、图片等输入插件）、支持移动端、主题可换、参数可 JSON 导入导出。

## 落到他的视频工作流

- 所有网页动效/3D 段的"调参台"：GSAP 缓动时长、three.quarks 粒子速度/大小、Three.js 灯光角度、hairline 的 intensity——先在面板上拖到好看，再把参数导出 JSON 存档，逐帧捕获时读同一份参数，保证可复现。
- 给他本人验收用：把段做成带面板的预览页，他拖滑杆选效果，比来回改代码截图快。
- 注意：面板是工具不是画面的一部分，正式捕获/录制时隐藏面板（或捕获区域只含画布），别把 UI 录进成片。

## 用法要点

```bash
npm install tweakpane   # TypeScript 开发另需 @tweakpane/core；只写不装
```

```ts
import { Pane } from "tweakpane";
const params = { speed: 1.0, color: "#4f8cff", glow: true };
const pane = new Pane({ title: "段参数" });
pane.addBinding(params, "speed", { min: 0, max: 3, step: 0.01 });
pane.addBinding(params, "color");
pane.addBinding(params, "glow");
pane.on("change", () => applyParams(params));
// 存档/复现：pane.exportState() / pane.importState(state)
```

- 参数对象先行：写动效/场景时把可调量都收进一个 params 对象，后加面板零成本；最终参数 JSON 与段工程一起存，系列视频复用同一套。
- monitor 绑定看帧率/粒子数，调参时防性能爆掉。

## 安装前提与成本

- MIT 免费，npm 或 CDN 即用；无账号无付费层。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
