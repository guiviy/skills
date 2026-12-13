# three.quarks — Three.js 粒子与 VFX 引擎

来源：github.com/Alchemist0823/three.quarks（MIT，2026-12-13 核实，文档 quarks.art）。短链跳转被截断为 `github.com/Alchemist0823/`，按任务名核对为此仓库。

## 是什么

- Three.js 的高性能粒子系统/VFX 库（TypeScript）：批渲染减少 draw call，发射器（点/锥/球等 shape）+ 行为（behaviors，如 SizeOverLife、颜色/速度随生命变化）组合出火焰、火花、烟雾、魔法拖尾、爆炸。
- 有可视化编辑器（quarks.art/create，WYSIWYG 调粒子），可导入 Unity Shuriken 粒子系统；支持 WebGL 与 WebGPU（`three.quarks/webgpu`）两套 BatchedRenderer，React 集成可用。
- 定位是游戏/互动 VFX，API 接近 Unity 粒子系统，熟悉 Shuriken 的人上手快。

## 落到他的视频工作流

- 特效段/特效层：神话英雄系列的法术光效、片头粒子汇聚成 Logo、转场火花、产品展示的环境粒子——在 Three.js 场景里做，逐帧捕获成段或带 alpha 叠到 Muse 片段上。
- 与 react-postprocessing 搭配：粒子+Bloom 辉光是出质感的固定组合；与 GSAP/Motion 分工：那两个管 DOM/SVG 动效，粒子这种成千上万个体的模拟归 quarks。
- Muse 直出也能生成粒子画面但不可控、不可复用；quarks 的优势是参数可调、同一特效换颜色/速度批量复用成系列模板。

## 用法要点

```bash
npm install three.quarks   # 前提 three；只写不装
```

```js
import * as THREE from "three";
import { BatchedRenderer, ParticleSystem, PointEmitter } from "three.quarks";

const batchRenderer = new BatchedRenderer();
scene.add(batchRenderer);
const particles = new ParticleSystem({
  duration: 2, looping: true,
  startLife: 1, startSpeed: 3, startSize: 0.2,
  shape: new PointEmitter(),
  // material / behaviors: SizeOverLife、ColorOverLife 等
});
batchRenderer.addSystem(particles);
scene.add(particles.emitter);
// 动画循环或逐帧出片时固定步长推进：
batchRenderer.update(1 / 30);
```

- 先在可视化编辑器里调出效果、导出 JSON 再在代码里加载，比纯手写参数快；Unity 现成粒子资产可导入复用（注意资产授权）。
- 出片确定性：固定 delta 步长推进、固定随机种子（若 API 支持），逐帧截 canvas；透明底叠加时注意粒子材质的 blending 与 alpha 预乘，叠到实拍上先小样验证边缘。

## 安装前提与成本

- MIT 免费；需要 Three.js 基础。WebGPU 路径更新但兼容性窄，出片求稳用 WebGL。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
