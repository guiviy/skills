# Three.js — 网页 3D 引擎（WebGL/WebGPU）

来源：github.com/mrdoob/three.js（MIT，2026-12-13 核实，官网 threejs.org）。短链精确跳转此仓库。

## 是什么

- 网页 3D 的事实标准库：场景/相机/几何/材质/光照/动画，当前构建含 WebGL 与 WebGPU 渲染器，另有 SVG/CSS3D 渲染器作为 addons。
- 生态庞大：examples 海量现成效果、GLTF 模型加载、后期（postprocessing）、物理（rapier）、粒子（three.quarks）、React 封装（react-three-fiber）。
- 轻量、跨浏览器；做交互 3D 与"网页录制成片"都行。

## 落到他的视频工作流

- 真 3D 段的主力（比 Blender 快、比线稿图真）：产品 360° 旋转展示、Logo 3D 入场、地球/数据地形、文字 3D 挤出、机械结构旋转讲解。
- 确定性出片：固定步长推进动画（不用墙钟），逐帧 `renderer.render` 后截 canvas，PNG 序列→ffmpeg 合 1280×720 段，与 Muse 10 秒片段拼接。
- 分工：简单 3D 与快速迭代用 Three.js；真实材质/模拟/电影级渲染用 Blender；React 项目里用 R3F 写法，粒子加 three.quarks、物理加 react-three-rapier、后期加 react-postprocessing。

## 用法要点

```bash
npm install three   # 或 CDN import map；只写不装
```

```js
import * as THREE from "three";
const renderer = new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true });
renderer.setSize(1280, 720);
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, 1280 / 720, 0.1, 100);
camera.position.set(3, 2, 5); camera.lookAt(0, 0, 0);
scene.add(new THREE.Mesh(
  new THREE.BoxGeometry(1, 1, 1),
  new THREE.MeshStandardMaterial({ color: 0x4f8cff })
));
scene.add(new THREE.DirectionalLight(0xffffff, 2));
// 出片：按帧推进而非实时播放
for (let f = 0; f < 300; f++) {
  scene.rotation.y = (f / 300) * Math.PI * 2;
  renderer.render(scene, camera);
  // 截 canvas -> frame_0001.png
}
```

- 截 canvas 需 `preserveDrawingBuffer: true` 或在 render 后同步 `toDataURL`，否则截到空白。
- 模型用 GLTF/GLB（`GLTFLoader`），贴图与模型授权逐个确认；光照用环境贴图（RoomEnvironment/HDRI）比手调灯光出质感快。
- 色彩：`renderer.outputColorSpace` 与材质贴图的 colorSpace 设对，否则成片发灰/过饱和。

## 安装前提与成本

- MIT 免费，浏览器即跑；成本在建模/资产与调参时间。WebGPU 渲染器仍在演进，出片求稳用 WebGL。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
