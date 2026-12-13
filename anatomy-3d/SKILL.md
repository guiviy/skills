# Anatomy — 等距机械/系统讲解图 Agent 技能

来源：github.com/wheresryan22/anatomy（MIT，2026-12-13 核实，官网 skills.wheresryan.sh/anatomy）。短链跳转被截断为 `github.com/wheresryan22/a`，按任务名核对为此仓库（同作者还有 anatomy-community / anatomy-figures）。名实提醒：核心是等距 SVG 线稿+实色块讲解图，不是真 3D 剖面软件；3D 模式标注 beta。

## 是什么

- Agent 技能：给一个技术概念，它先"发明"一个工作原理即概念本身的实体物（如缓存键→弹子锁），再用几十个小而实的着色部件拼成等距图，装进带标题、提示、实时读数的卡片，指针/键盘可互动。
- 三种图：SVG（核心，四色调着色、由后往前绘制，可导出独立 HTML 或内嵌样式的 .svg）、SVG+WebGL（火焰/水/辉光/蒸汽等 shader 层夹在前后 SVG 之间）、3D beta（部件真 3D 转动后按其规则重投影）。
- 自带校验：kit/audit.mjs 证明几何关系（不穿模、端点有支撑、遮挡顺序正确），capture/drive 脚本在无头 Chrome 里截图自检。只需 Node 内置模块，无 API key、无 npm install。

## 落到他的视频工作流

- 科普/机制讲解段：讲缓存、限流、锁、流水线这类抽象概念时，一张会动的等距机械图比纯口播+字幕强得多；捕获互动过程（驱动指针/按键脚本）成 10 秒段。
- 与 anatomy-reveal 分工：Anatomy 讲"系统/概念"（发明隐喻物），anatomy-reveal 拆"真实产品"（照实物建模爆炸图并直接出 MP4）。与 hairline 分工：hairline 是 33 个预制图，Anatomy 是按题现画。
- 风格是浅色纸面线稿风，与 Muse 写实片段拼接时建议整段做成"讲解卡"样式（留边框/标题），风格切换反而显 intentional，不要硬融。

## 用法要点

```bash
npx skills add wheresryan22/anatomy -g   # 选目标 Agent；只写不装
# 然后在 Agent 里：
# /anatomy explain how a token bucket rate limiter works, interactive
```

- 产出是 HTML/SVG 页面；出片用其 capture/drive 脚本或无头 Chrome 按脚本驱动互动并逐帧截图，PNG 序列→ffmpeg 合段。检查脚本需 Chrome/Chromium（找不到设 CHROME_PATH）。
- 先审隐喻是否准确：图再漂亮，机制映射错了就是误导——交付前核对每个部件对应的概念与读数逻辑。

## 安装前提与成本

- MIT 免费；Node + Chrome 即可，无账号。生成质量依赖所用 Agent 模型，复杂图要多轮自检迭代。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
