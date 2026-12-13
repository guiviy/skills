# Manim — 程序化讲解动画

来源：github.com/ManimCommunity/manim（MIT 双授权，文档 docs.manim.community，2026-12-13 核实，文档版本 v0.22.1）。社区维护版（ManimCE），源自 3Blue1Brown 的 Grant Sanderson 原版（3b1b/manim）；官方建议用社区版，安装说明与原版互不通用、混用会出问题。本技能只记录用法，未安装。

## 在视频工作流哪一步用

- **讲解/信息层**：AI 片段演不了或演不准的东西——公式推导、数据图表、地图/阵型示意、时间线、人物战力卡、片头标题动画。Manim 的强项是「精确」：每个图形的位置、变形、时序都由代码定死，可复现、可微调。
- **透明叠加层**：渲染带透明背景的标注/箭头/数值动画，叠到 AI 片段上（ffmpeg overlay 合成）。
- 不适合：写实画面（那是 AI 生成的活）、批量模板字卡与字幕（remotion/hyperframes 更顺手）、人工精剪（concat）、长切短（autoclip）。

## 安装前提与成本（只写不装）

- 免费，MIT，商用无授权费。
- 前提：Python + ffmpeg；系统级依赖（Cairo/Pango 等）按操作系统走官方安装页；官方现推荐用 `uv` 管理：`uv init` 建项目后 `uv add manim`，或传统 `pip install manim`。也有官方 Docker 镜像 `manimcommunity/manim`。
- LaTeX 是可选件：只有 `MathTex`/`Tex` 公式排版需要；纯文字/图形场景不用装。中文文字用 `Text` 并指定本机已有中文字体，避免缺字方块。
- 渲染吃 CPU，复杂场景慢；先低清预览、定稿再出正式分辨率。

## 典型用法

```python
from manim import *

config.pixel_width = 1280      # 与 AI 片段同为 1280×720，拼接不缩放
config.pixel_height = 720
config.frame_rate = 30         # 与目标片段 fps 一致，先 probe 再定

class TitleCard(Scene):
    def construct(self):
        title = Text("神话英雄", font="Noto Sans CJK SC", font_size=72)
        sub = Text("第一集", font="Noto Sans CJK SC", font_size=36).next_to(title, DOWN)
        self.play(Write(title), run_time=1.2)
        self.play(FadeIn(sub, shift=UP), run_time=0.6)
        self.wait(1.0)         # 停留时长按 TTS/旁白量好再填
        self.play(FadeOut(title), FadeOut(sub), run_time=0.5)
```

```bash
manim -p -ql scene.py TitleCard        # 低清预览（-p 播放，-ql 快速低质）
manim -qm -r 1280,720 scene.py TitleCard   # 正式出片：-r 定分辨率
manim -t -r 1280,720 scene.py Overlay      # -t 透明背景，做叠加层
```

- 核心概念：`Scene.construct()` 里排动画；`self.play(动画, run_time=秒)` 控制每步时长，`self.wait(秒)` 停留；常用动画 `Create/Write/FadeIn/FadeOut/Transform`，对象用 `Text/MathTex/Axes/BarChart/Arrow` 等 Mobject。
- 时序对齐：旁白 TTS 先量时长，再把各 `run_time/wait` 之和凑到旁白长度；不要渲染完才发现对不上。声音最终在 ffmpeg 里混（生成片段底噪压 0.2 的规矩照旧），Manim 自带 `add_sound` 只适合草稿预览。
- 输出默认落在 `media/videos/...` 下，交付前 probe 验证分辨率/fps/时长。

## 与 AI 片段拼接

- Manim 片段与 AI 片段 fps/时基可能不同：拼接一律走 concat filter + 每路 `fps` + `setpts=PTS-STARTPTS` 归一化重编码，禁用 concat demuxer + `-c copy`（会静默丢段/错位）；拼完验双流时长 + 每段抽一帧。
- 透明叠加层先确认输出带 alpha 通道再 overlay，别把黑底直接盖上去。

## 与已有技能的分工

- **manim**：数学/图表/示意类精确动画（本技能）。**remotion**：React 模板化字卡、字幕、批量变体。**hyperframes**：HTML/CSS 动画出片。**ffmpeg-skill**：拼接、混音、响度、导出验证。**concat**：人工时间线。**autoclip**：长视频切高光。**whisperx/librosa/openverse**：字幕时间轴/鼓点/素材，Manim 不管这些。

## 坑

- 装错版本：社区版与 3b1b 原版的安装/ API 说明不能混用，查文档认准 docs.manim.community。
- 中文缺字：`Text` 不指定字体时可能方块；先确认字体名在本机存在。
- 公式乱码多半是没装 LaTeX 或宏包缺失；能用 `Text` 排的就别上 `MathTex`。
- 默认分辨率/帧率不等于交付规格，每次显式设 `pixel_width/pixel_height/frame_rate` 或 `-r`。
- 动画总时长是各 `run_time + wait` 之和，改一处全片时序都变；定稿前用低清版对一遍旁白。
