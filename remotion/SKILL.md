# Remotion — React 程序化出片框架（本体）

来源：github.com/remotion-dev/remotion（特殊授权，见下；官网 remotion.dev，2026-12-13 核实 README 与 LICENSE.md）。用 React 组件逐帧定义视频：每一帧是 `useCurrentFrame()` 的函数，渲染出 MP4。**与第③组 Remotion Skills 的分工：本技能是框架本体（怎么写 Composition、怎么渲染、授权边界）；Remotion Skills 是给编码 Agent 的官方指导规则包（写 Remotion 代码时遵循的规范），两者配合用，不互相替代。**本技能只记录用法，未安装。

## 在视频工作流哪一步用

- **程序化组装步**：把每轮 ≤6 条 10 秒 AI 片段按模板组装成片——片头字卡、人物介绍卡、逐字字幕、转场、片尾；同一模板换文案/换片段批量出变体（多集系列、A/B 封面帧）。
- **数据驱动画面**：排行榜、战力数值、进度条这类「数字变、版式不变」的画面，props 传入即出片。
- 不适合：写实画面生成（AI 直出的活）、公式级精确讲解动画（manim）、人工逐帧精剪（concat）、长视频找高光（autoclip）。

## 安装前提与成本（只写不装）

- 前提：Node.js；官方起步 `npx create-video@latest` 建项目，`npx remotion studio` 本地预览，`npx remotion render <CompositionId> out.mp4` 出片。云渲染（Lambda 等）另计云费用，个人本地渲染不需要。
- **授权不是开源**：源码公开但属 source-available，Remotion 自有 License。2026-12-13 核实条款：
  - **Free License（免费，含商用）**：个人（无论个人还是商业用途）、≤3 人的营利组织、非营利组织、尚在评估未商用者。个人创作者做变现频道在此列，不用付费。
  - **Company License（付费）**：超出上述范围的营利组织。官方 FAQ 现价：Creators $25/人/月（做视频的人按席位，含用 Agent/Studio 做的人）；Automators $0.01/次渲染、$100/月最低消费（做自动化/SaaS 渲染）。价格会变，真到付费那步以 remotion.dev/docs/license 为准。
  - 所有人共同红线：不得把 Remotion 本体或其衍生品拿去卖/转授权；不得做让他人绕过授权的服务。
  - 若将来以公司主体运营且团队 >3 人，重新核对授权再继续用——这是合规动作，不是可选项。

## 核心模式

```tsx
// src/Root.tsx：登记 Composition，规格先定死，中途不改
import {Composition} from 'remotion';
import {MyVideo} from './MyVideo';

export const RemotionRoot = () => (
  <Composition
    id="MyVideo"
    component={MyVideo}
    durationInFrames={300}   // 10 秒 × 30fps；帧数 = 秒数 × fps
    fps={30}
    width={1280}             // 与 AI 片段同为 1280×720
    height={720}
  />
);
```

```tsx
// 动画只由帧号驱动：interpolate/spring，不用 CSS 动画、不用墙钟时间
import {AbsoluteFill, Sequence, interpolate, useCurrentFrame, useVideoConfig} from 'remotion';

export const MyVideo = () => {
  const frame = useCurrentFrame();
  const {fps} = useVideoConfig();
  const opacity = interpolate(frame, [0, fps], [0, 1], {extrapolateRight: 'clamp'});
  return (
    <AbsoluteFill style={{opacity}}>
      <Sequence from={0} durationInFrames={3 * fps}>{/* 片头字卡 */}</Sequence>
      <Sequence from={3 * fps} durationInFrames={7 * fps}>{/* AI 片段 + 字幕 */}</Sequence>
    </AbsoluteFill>
  );
};
```

- `Sequence`/`Series` 排时序：子组件内 `useCurrentFrame()` 从 0 重新计；转场用 `@remotion/transitions` 的 `TransitionSeries`。
- 确定性铁律：禁用 `Math.random()` 与 `Date.now()`，随机用官方 `random(seed)`，否则预览与渲染对不上、重渲染结果漂移。
- 字幕：whisperx 的词级时间表（秒）× fps 换算成帧，逐词高亮；鼓点：librosa 节拍表（秒）同样换帧对齐切镜。
- 渲染前先渲一小段验证（`--frames=0-45`），确认素材路径/字体/字幕无误再整片渲染；出片后 probe 验证时长/分辨率/音轨。

## 与已有技能的分工

- **remotion（本体）**：React 模板组装与批量变体（本技能）。**Remotion Skills（第③组）**：写 Remotion 代码时的 Agent 规范。**hyperframes**：同为程序化出片，但走 HTML/CSS 路线——已有网页动效资产选它，React 生态/组件复用选 Remotion。**manim**：公式图表精确动画。**ffmpeg-skill**：最终拼接归一化（concat filter 重编码、禁 -c copy）、混音响度、导出验证——Remotion 出的片段进合集仍走这条。**concat/autoclip**：人工精剪/长切短。**whisperx/librosa/openverse**：字幕时间/鼓点/素材供给端。

## 坑

- 帧思维：所有时长先换帧再写代码，fps 中途改动会让全部时序错位。
- 素材（AI 片段、字体、音频）路径与加载时机要处理好，预览正常不等于渲染正常——小段试渲是必做步。
- 混音规矩不变：生成片段底噪压到对白之下（约 0.2），TTS 时长先量；Remotion 里排好的音量最终仍以 ffmpeg 响度验证为准。
- 授权误读：看到 GitHub 公开就当 MIT 用是错的；个人免费含商用，但团队规模变化要复核。
