# react-postprocessing — R3F 后期特效链（Bloom/景深/噪点）

来源：github.com/pmndrs/react-postprocessing（MIT，2026-12-13 核实）。短链跳转被截断为 `github.com/pmndrs/react-p`，按任务名核对为此仓库。包名 `@react-three/postprocessing`，是 pmndrs/postprocessing 对 react-three-fiber 的封装。

## 是什么

- 给 Three.js/R3F 场景加全屏后期：Bloom 辉光、DepthOfField 景深、Noise 噪点、Vignette 暗角、色差、故障（Glitch）、扫描线、色调映射等，声明式 JSX 组合。
- 底层 EffectPass 自动合并 effects、减少 render pass，WebGL2 MSAA 默认开，抗锯齿与性能优于 three/examples 的传统 pass 链。
- 前提是已有 R3F 场景；它不建模、不打光，只做"最后一层滤镜"。

## 落到他的视频工作流

- 3D 段的电影感：产品展示加 Bloom+暗角、粒子特效（three.quarks）加辉光、机械剖面加景深虚化背景——同一场景开/关后期就是"素模 vs 成片"的区别。
- 与 Muse 片段的质感统一：轻噪点+暗角能把网页 3D 段和 AI 生成段的观感拉近，减少拼接跳戏。
- 别滥用：景深/辉光过量会糊字、吃性能；讲解类段落优先清晰，后期只做轻量点缀。

## 用法要点

```bash
npm install @react-three/postprocessing   # 前提：three + @react-three/fiber；只写不装
```

```tsx
import { EffectComposer, Bloom, DepthOfField, Noise, Vignette } from "@react-three/postprocessing";

<EffectComposer multisampling={4}>
  <Bloom luminanceThreshold={0.2} luminanceSmoothing={0.9} height={300} />
  <DepthOfField focusDistance={0} focalLength={0.02} bokehScale={2} />
  <Noise opacity={0.08} />
  <Vignette eskil={false} offset={0.1} darkness={0.7} />
</EffectComposer>
```

- 出片确定性：Noise/Glitch 含随机成分，逐帧捕获时固定随机种子或改用时间参数驱动，避免重渲结果不一致；渲染分辨率直接设 1280×720（或 2x 超采样）。
- 性能：Bloom/景深是吃 GPU 的大户，帧捕获时无所谓实时帧率，但别在预览时开满档卡死浏览器。

## 安装前提与成本

- MIT 免费；依赖 three 与 react-three-fiber 生态，版本要对齐（R3F v9 / React 19 一代）。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
