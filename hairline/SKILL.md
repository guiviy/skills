# hairline — 等距线稿图（指针响应）React/DOM 组件

来源：github.com/lucasmarkes/hairline（MIT，2026-12-13 核实）。短链跳转被截断为 `github.com/lucasmarkes/ha`，按任务名核对为此仓库。名实提醒：它不是通用的"SVG 动态线条"库，而是 33 个预制的等距（isometric）线稿图，图形随指针位置响应变形。

## 是什么

- 33 个等距线稿 figure：卡片托盘（riffle）、柱阵地形（terrain）、点阵磷光（phosphor）、键盘、电梯、笔记本、终端、服务器机柜、提交图分支、保险库、储物柜、挂锁、配线架等，偏科技/系统隐喻。
- 零依赖、ESM only；React 18+ 为可选 peer（`@lucasmarkes/hairline/react`），非 React 用原生 DOM 入口。figure 填满父元素宽度、5:4 宽高比，`intensity` 控制响应强度。
- 在线演示 hairline.lucasmarkes.com，可拖 intensity 滑杆看效果。

## 落到他的视频工作流

- 极简讲解段背景/主视觉：讲服务器、缓存、队列、版本控制时，线稿图自己会动，比静态 PPT 图高级；程序化模拟指针轨迹（正弦/关键帧路径）逐帧捕获成段。
- 片头/转场底纹：terrain 柱阵、phosphor 点阵做低对比背景，上面叠字卡。
- 局限：题材被 33 个预制图框死，自定义物体画不了——要自定义机械/产品图用 anatomy 或 anatomy-reveal；要真 3D 用 Three.js/Blender。

## 用法要点

```bash
npm i @lucasmarkes/hairline   # 只写不装；或 shadcn 方式添加
```

```tsx
import { Terrain } from "@lucasmarkes/hairline/react";
export function Hero() { return <Terrain />; }
```

```ts
import { terrain } from "@lucasmarkes/hairline";
const figure = terrain(document.getElementById("figure")!, { play: true });
figure.update({ intensity: 0.8 });
// figure.destroy();
```

- 出片：无指针环境下要自己喂指针坐标/强度随时间变化，逐帧截图；5:4 画幅与 16:9 成片不一致，构图时预留裁切或加背景板补满 1280×720。
- 线条细，压缩后易糊：捕获时用 2x 尺寸再缩到 720p，线宽/对比度适当加粗加深。

## 安装前提与成本

- MIT 免费，npm 即装；无账号无付费层。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
