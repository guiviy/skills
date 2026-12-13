# Anatomy Reveal — 产品爆炸拆解图与揭晓短片 Agent 技能

来源：github.com/annnguyentt/anatomy-reveal-skill（MIT，2026-12-13 核实）。短链跳转被截断为 `github.com/annnguyentt/an`，按任务名核对为此仓库（仓库名带 -skill 后缀）。

## 是什么

- Agent 技能：把任意实物（意式咖啡机、耳机、水壶、球鞋、椅子、吉他、手表、香水瓶……）按真实尺寸重建成等距"解剖图"——几十个小而实、凸面的部件，墨线纸面风。
- 两种产出：①互动拆解页（拖拽旋转、悬停拆开、按键操作功能）；②揭晓短片 MP4：30fps，9:16 1080×1920（默认）/ 4:5 / 1:1 / 16:9 1920×1080，默认 10 秒（3–60 秒可调），物体翻滚入场→切微距特写→外壳与内部件爆炸式散开。
- 输入可以是一张产品照片，也可以只给名字。仓库自带完整示例：双锅炉意式咖啡机（82 个部件）及 demo 成片。

## 落到他的视频工作流

- 与他的格式天然对齐：默认就是 10 秒段——产品拆解/结构讲解段直接出 MP4，缩放统一到 1280×720（或竖屏规格）后与 Muse 直出片段用 concat filter 拼接。
- 选题面：神话/科技系列里讲"法器/装备/机器内部结构"，或带货向产品结构展示；等距线稿风自成一段"讲解卡"，与写实片段风格区隔明确。
- 与 anatomy 分工：anatomy 发明隐喻物讲抽象概念；本技能照真实产品拆解并直接出片。与 Blender 分工：要线稿图解速度用它，要真实材质光影用 Blender。

## 用法要点

```bash
git clone https://github.com/annnguyentt/anatomy-reveal-skill ~/.claude/skills/anatomy-reveal  # 只写不装
# 然后对 Agent 说：
# "Make an anatomy reveal video of a Moka pot."
# "Here's a photo of my sneaker. Dissect it and make a 10-second reveal film."
# 手工模式：node scripts/new-project.mjs my-object
```

- 前提：Node.js 20+、Chrome/Chromium/Edge（自动探测，找不到设 CHROME_PATH）、ffmpeg、ImageMagick 7（magick）。
- 出片参数先定：画幅（横屏选 16:9 再缩 1280×720；竖屏成片选 9:16）、时长与相邻 Muse 段对齐、fps 统一后再拼接，禁用 -c copy。
- 部件命名与结构准确性要人工核：AI 重建的内部结构是"示意"级，讲真实产品时别把示意当工程图宣传。

## 安装前提与成本

- MIT 免费；依赖均为免费工具，无账号。成本在 Agent 生成/迭代的算力与时间，复杂物体多轮修正。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
