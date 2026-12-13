# WhisperX — 词级字幕时间轴

来源：github.com/m-bain/whisperX（BSD-2-Clause，2026-12-13 核实 README 与对齐模型表）。在 Whisper 转写之上加三件套：faster-whisper 批处理推理（官方称 large-v2 可达 70× 实时）、wav2vec2 强制对齐出**词级时间戳**、VAD 预处理减幻觉；另可接 pyannote 做说话人分离。本技能只记录用法，未安装、未注册任何账号。

## 在视频工作流哪一步用

- **字幕步**：对白/TTS 定稿后、烧字幕前。普通 Whisper 只有句级时间戳且可差数秒；WhisperX 的词级时间戳才能做逐字高亮的卡拉 OK 字幕、字幕与口型/动作对齐。
- **对白质检**：转写生成片段的实际对白，与剧本比对，抓念错/漏念/时长超 10 秒镜头的问题。
- 输入优先用**干净的 TTS 干声文件**，不要拿混了生成底噪的成片去转——底噪越响，识别与对齐越飘。

## 安装前提与成本（只写不装）

- 免费开源。`pip install whisperx`（或 `uvx whisperx`）；另需 ffmpeg。
- GPU 路径需先装 CUDA toolkit 12.8（官方 README 现行要求）；CPU 也能跑：`--device cpu --compute_type int8`，慢但零门槛。
- 显存：官方称 large-v2 + beam_size=5 需 <8GB。RTX 4060 8GB 属贴边：降 `--batch_size`（如 4）、换 medium/small 模型、或 `--compute_type int8` 三选一，别硬上默认参数爆显存。
- 说话人分离（`--diarize`）额外需要 Hugging Face token 并同意 pyannote 模型协议——要注册账号，默认不用；真需要时由用户本人走安全录入，token 不进聊天/文件/记忆。
- 首次运行会下载 Whisper 与对齐模型（数百 MB–数 GB），预留磁盘与时间。

## 典型用法

```bash
# 中文对白：词级时间戳 + SRT 里逐词高亮
whisperx tts_line.wav --model large-v2 --language zh --highlight_words True

# 显存紧张：小批次 + int8
whisperx tts_line.wav --model medium --language zh --batch_size 4 --compute_type int8

# 纯 CPU 兜底
whisperx tts_line.wav --model small --language zh --device cpu --compute_type int8
```

- 中文对齐有现成模型：代码表里 `zh` 对应 `jonatasgrosman/wav2vec2-large-xlsr-53-chinese-zh-cn`，传 `--language zh` 自动选；中文无空格分词，词级切分粒度与英文不同，逐字高亮前先看一遍输出分段是否合理。
- Python 管线三步：`load_model → transcribe（批处理）→ load_align_model + align`，结果 `segments` 里每词带 `start/end`；需要时再 `assign_word_speakers` 贴说话人标签。批处理大文件时及时释放模型显存（官方示例给了 gc 写法）。
- 输出格式与参数以 `whisperx --help` 为准（srt/vtt/json 等）；要喂 remotion 字幕组件或 ffmpeg-skill 的 karaoke 字幕，优先拿 json 词级表再转换。

## 已知台词的正确姿势（本工作流关键）

- TTS 台词文本是已知的：WhisperX 只借它的**时间戳**，字幕文字以剧本为准。转写文本与剧本逐句比对，不一致处先判断是 TTS 念错还是识别错，再决定重录还是改字幕——不要把识别错字直接烧上屏。
- 先量每句 TTS 时长：超 10 秒镜头的台词先缩句/调速（既有铁律），再做对齐，免得返工。
- 专有名词（角色名、招式名）识别最容易错，校对时重点盯；官方也提示长音频可用 `--interleaved_context` 改善标点与专名。

## 与已有技能的分工

- **whisperx**：词级时间戳与转写质检（本技能）。**ffmpeg-skill**：把字幕烧录/封装、混音、拼接（其 caption 工具也能接现成转写稿）。**autoclip/concat**：自带自动字幕，适合长视频粗剪/人工精剪；要逐字卡拉 OK 精度时才上 WhisperX。**remotion**：拿词级表做动画字幕。**librosa**：鼓点，不管人声。**openverse**：素材，不管字幕。

## 局限与坑

- 官方明示：重叠说话处理不好；说话人分离远非完美；数字/符号类词（如「2014.」「£13.60」）不在对齐模型字典里，可能没有时间戳——字幕里这类词手动补时。
- 对齐模型是语言专属的：换语言必须换模型，`--language` 传错全盘皆错。
- 批处理转写默认关 `condition_on_prev_text` 减幻觉，代价是上下文连贯性略差；长音频权衡 `--interleaved_context`。
- 模型越大时间戳不必然越准（官方称对齐模型加大帮助不大），先小模型跑通流程再升级。
