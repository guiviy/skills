# Motion Design Skill — 迪士尼 12 法则动效导演技能

来源：github.com/LottieFiles/motion-design-skill（MIT，2026-12-13 核实）。短链跳转被截断为 `github.com/lottiefiles/mo`，按任务名与组织仓库核对为此仓库。

## 是什么

- 给 AI Agent 的动效设计原则技能，哲学优先、与实现无关：先定 timing、easing、编舞（choreography）与情绪意图，再写动画代码；CSS、Framer Motion/Motion、GSAP、Lottie 都适用。
- 结构：核心 SKILL.md（8 步检查单、动效人格原型、时长/缓动表、属性选择、常见模式、质量规则）+ director/ 深挖（三大支柱、迪士尼 12 法则 UI 化、情绪→动效映射、编舞、叙事结构）+ reference/ 查表（timing/easing、排障）。
- 它是"导演"不是"渲染器"：本身不产出视频文件；README 提到的 Creator MCP 可导出 MP4/GIF/WebM/dotLottie，那是 LottieFiles 的外部服务。

## 落到他的视频工作流

- 写任何动效段之前先过一遍：片头字卡（预备动作+跟随）、转场（弧线、缓入缓出）、产品拆解（夸张与次要动作的度）、粒子特效（挤压拉伸别过头）。把原则翻成具体参数：时长几百毫秒、哪条 easing、元素错峰几帧。
- 审 Muse 直出片段的动效感：人物动作是否缺预备/跟随、镜头运动是否匀速发假——用 12 法则的语言改提示词（如加 anticipation、overshoot、settle），比"更生动一点"有效。
- 与 ui-ux-pro-max 分工：那边定静态视觉系统，这边定"怎么动"；与 GSAP/Motion 分工：这边出导演决策，那边执行。

## 用法要点

```bash
npx skills add LottieFiles/motion-design-skill   # 支持 40+ Agent；只写不装
```

- 典型问法："Review my animation code and suggest improvements based on motion design principles"；或先给场景意图（情绪、时长、平台），让它出 timing/easing/错峰方案再编码。
- 落地检查：每个动效段交付前过 8 步检查单与质量规则；时长表别照抄 UI 的毫秒数到视频——视频段是 10 秒量级，要把微交互时长放大到镜头节奏，但缓动曲线与错峰逻辑通用。
- Creator MCP（`creator.mcp.lottiefiles.com/mcp`）需连接外部服务、可能涉及账号/额度，未连接、未注册；要用先确认成本与数据去向。

## 安装前提与成本

- 技能本身 MIT 免费，npx 安装；不装也能把原则当检查单手工用。外部 MCP 导出服务的计费以 LottieFiles 官网为准，不默认开通。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
