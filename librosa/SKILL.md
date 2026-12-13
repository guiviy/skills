# librosa — 鼓点与卡点分析

来源：github.com/librosa/librosa（ISC 授权，文档 librosa.org，2026-12-13 核实）。Python 音频/音乐信号处理库，音乐信息检索（MIR）的基础件：节拍跟踪、起音检测、频谱特征等。本技能只记录用法，未安装。

## 在视频工作流哪一步用

- **卡点步**：BGM 定下来之后、剪辑之前。先算出 BPM 与每个鼓点的时间位置，切镜、转场、字卡弹出、招式定格都对齐鼓点，片子立刻有节奏感。
- **选曲质检**：新找的配乐（openverse 等来源）先测 BPM 与节拍稳定性，太飘/太慢的曲子在剪之前就淘汰。
- 它只产出**时间表**，不动画面：切分拼接交给 ffmpeg-skill，帧级排版交给 remotion/hyperframes，人工微调交给 concat。

## 安装前提与成本（只写不装）

- 免费，ISC，商用无授权费。`pip install librosa`（或 conda-forge）。
- 依赖较重（numpy/scipy/numba/soundfile 等科学计算栈），装进独立虚拟环境，别污染其他项目。
- 解码格式以 soundfile 支持为准；遇到解不了的 mp3/m4a，先用 ffmpeg 转 wav 再分析——反正混音前也要统一格式。

## 典型用法

```python
import librosa
import numpy as np
import json

y, sr = librosa.load("bgm.wav")          # 默认单声道、sr=22050，测节奏足够

# 节拍跟踪：tempo（BPM）+ 每个鼓点的秒数
tempo, beat_times = librosa.beat.beat_track(y=y, sr=sr, units="time")
bpm = float(np.asarray(tempo).reshape(-1)[0])   # 新版 tempo 可能是数组，这样取稳妥

# 起音检测：每个声音事件的起始点（鼓击、拍手、音效落点）
onset_times = librosa.onset.onset_detect(y=y, sr=sr, units="time", backtrack=True)

print(f"BPM ≈ {bpm:.1f}")
print("beats:", [round(float(t), 3) for t in beat_times])
json.dump({"bpm": bpm, "beats": [float(t) for t in beat_times]},
          open("beats.json", "w"))
```

- `beat_track` 回答「脉搏多快、鼓点在哪」；`onset_detect` 回答「哪些时刻有声音事件发生」。卡切镜用 beats，卡音效/动作落点用 onsets，两者可互相吸附（相差 <80ms 视为同一点）。
- `backtrack=True` 把起音点从能量峰值回推到声音真正开始处，对齐动作帧更准。
- 衔接剪辑：切点从 beat_times 里挑，优先落在乐句边界（每 4/8 拍）而非每一拍；喂 remotion 时秒数 × fps 取整成帧号；喂 ffmpeg 时作 `trim`/转场的时间参数。
- 10 秒 AI 片段与 BGM 对齐：先看片段时长内落几个完整小节，BGM 裁剪/循环点选在小节线上，再淡入淡出，别在鼓点中间硬切。

## 与已有技能的分工

- **librosa**：节奏分析出时间表（本技能）。**openverse**：找 BGM/音效素材。**ffmpeg-skill**：按时间表切分、拼接（concat filter 归一化重编码）、混音响度。**remotion/hyperframes**：按帧号排字卡/转场卡点。**whisperx**：人声词级时间，不管鼓点。**concat/autoclip**：人工/自动剪辑，librosa 的表可作参考标记。**manim**：讲解动画，节奏由 run_time 手排，不靠它。

## 坑（卡点翻车基本都在这几条）

- **半速/倍速误判**：tempo 估计天然有歧义，测出 75 BPM 可能真值 150。拿不准时把 BPM ×2/÷2 各听一遍再定，beat 间隔随之翻倍/减半。
- **不给重拍相位**：beat_track 只给鼓点序列，不标哪一拍是小节第一拍（downbeat）。切点落在弱拍上会别扭，需人工听一遍定相位偏移。
- **不规则音乐失效**：自由节奏、氛围垫乐、纯人声清唱没有稳定脉搏，测出的表不可信——这类曲子靠耳朵剪。
- **生成片段的底噪会污染分析**：分析对象应是干净 BGM 文件，不要拿混了生成底噪的成片测鼓点。
- **别每拍都切**：鼓点表是候选集不是命令；镜头最短时长、对白完整性优先，卡点服从叙事。
- 版本差异：`tempo` 返回标量还是数组随版本变，代码里用上面的 `np.asarray(...).reshape(-1)[0]` 兼容写法。
