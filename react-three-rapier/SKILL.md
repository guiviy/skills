# react-three-rapier — R3F 刚体物理（Rapier WASM）

来源：github.com/pmndrs/react-three-rapier（MIT，2026-12-13 核实）。短链跳转被截断为 `github.com/pmndrs/react-t`，按任务名核对为此仓库。包名 `@react-three/rapier`，封装 Rust 写的 Rapier 物理引擎（WASM）。

## 是什么

- 给 react-three-fiber 场景加刚体物理：重力、碰撞、堆叠、关节、传感器、射线检测，声明式组件 `<Physics>`、`<RigidBody>`、各类 Collider。
- 版本注意：v2 支持 R3F v9 + React 19；React 18 项目要用 v1 + R3F v8，混装会出问题。
- API 文档在 pmndrs.github.io/react-three-rapier。

## 落到他的视频工作流

- 物理感动效段：Logo/产品从天而降砸出弹性、方块堆叠成字、球池、拆解部件掉落——真实碰撞比手K关键帧可信，且参数可调可复用成系列模板。
- 与 three.quarks 分工：quarks 管粒子（无碰撞的视觉模拟），rapier 管刚体（有碰撞的实体）；爆炸效果常两者同场：刚体碎片 + 粒子火花。
- Muse 直出能"演"物理但细节常穿帮（穿模、漂移）；讲解/产品类段落用真物理更稳。

## 用法要点

```bash
npm install @react-three/rapier   # 前提 three + @react-three/fiber + @react-three/drei；只写不装
```

```tsx
import { Canvas } from "@react-three/fiber";
import { Physics, RigidBody } from "@react-three/rapier";

<Canvas>
  <Physics gravity={[0, -9.81, 0]}>
    <RigidBody colliders="cuboid" position={[0, 3, 0]}>
      <mesh><boxGeometry /><meshStandardMaterial /></mesh>
    </RigidBody>
    <RigidBody type="fixed">
      <mesh position={[0, -1, 0]}><boxGeometry args={[10, 1, 10]} /><meshStandardMaterial /></mesh>
    </RigidBody>
  </Physics>
</Canvas>
```

- 出片确定性：物理是时间步进模拟，逐帧捕获时用固定步长推进（Physics 的 timeStep / paused + step），同一参数重渲结果一致；初始位置/冲量写死，别靠鼠标交互触发。
- 碰撞体尽量用简单形状（cuboid/ball/hull），复杂模型用 trimesh 慢且易抖；掉落段先小样看弹性/摩擦参数再终渲。

## 安装前提与成本

- MIT 免费；WASM 引擎随包加载，无账号。成本在 R3F 生态版本对齐与调参时间。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
