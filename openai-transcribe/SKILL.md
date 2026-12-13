# OpenAI Transcribe — 音频转写与说话人分离（Muse 适配）

核查日期：2026-12-13。来源：`openai/skills` 的 `skills/.curated/transcribe`（仓库已 deprecated，指向 `openai/plugins`；此项在旧仓库仍可读，plugins 中未确认对应项）。许可证 Apache-2.0。结构：SKILL.md + `references/api.md` + 唯一脚本 `scripts/transcribe_diarize.py`（约 276 行，已逐行读）。

## 学到的核心方法

- 决策规则：默认 `gpt-4o-mini-transcribe` + text 格式求快；要说话人标签才上 `gpt-4o-transcribe-diarize` + `diarized_json`；音频超约 30 秒保持 `chunking_strategy=auto`；diarize 模型不支持 prompt。
- 已知说话人参考：最多 4 人，`NAME=PATH` 形式，脚本把参考音频 base64 成 data URL 经 `extra_body` 传 `known_speaker_names/references`。
- 限制：单文件 25MB；格式 mp3/mp4/mpeg/mpga/m4a/wav/webm；输出 text/json/diarized_json。
- 脚本逻辑：argparse 收多个音频；校验格式枚举、--out/--stdout 互斥、diarized_json 必须配 diarize 模型、prompt 与 diarize 互斥；查 `OPENAI_API_KEY` 是否存在（只报有无）；超 25MB 只警告不拦截；`--dry-run` 打印 payload 不调 API；正式跑用 openai SDK 的 `audio.transcriptions.create`，结果写 `--out`/`--out-dir`/默认 `<stem>.transcript.txt|json`，自动建父目录。
- 流程纪律：先收齐输入（文件、格式、语言提示、说话人参考），跑完验转写质量/标签/分段边界，迭代时一次只改一个变量；输出归 `output/transcribe/`。

## 安全排查

- 密钥：只读 `OPENAI_API_KEY` 环境变量是否存在，不打印值；SKILL.md 明令不让用户在聊天里贴 Key——与 Muse 规则一致。但 SDK `OpenAI()` 还会吃 `OPENAI_BASE_URL` 等环境变量，环境被污染时音频可能被发往第三方端点，启用前要核环境。
- 外发数据：**音频本体 + 已知说话人参考音频（声纹性质）**都会发往 OpenAI。私人录音、会议、他人声音上云前必须用户明确同意；说话人参考尤其敏感。
- `--dry-run` 会把完整 payload 打到 stdout，其中含参考音频的 base64——日志/截图外传等于泄露参考音频，dry-run 时不要带 known-speaker，或先脱敏。
- 写文件：`--out`/`--out-dir` 任意路径、自动建目录、**静默覆盖**同名文件；跑前确认输出路径不盖原件。
- 无子进程、无下载代码、无任意命令执行；`--model` 与 JSON 形式的 `--chunking-strategy` 是透传参数，只影响 API 请求本身。依赖仅 openai SDK（uv/pip 安装）。

## Muse 适配映射与分工

- 默认走本地等价路径，不上云：系统技能 **transcribe-recordings**（`/opt/muse/skills/transcribe-recordings/`，本地 CTranslate2/faster-whisper 分块转写、断点续跑、不下载模型）管「把录音转成文字」。
- 要词级时间戳/卡拉 OK 字幕/对白质检：已有 `~/workspace/custom-skills/whisperx`（未安装，含安装前提与显存注意事项；说话人分离需 HF token，默认不用）。
- 本文件的增量：① 决策规则（快转 vs 分离、长音频分块、格式选择）；② 已知说话人参考这一招的概念；③ 上云前的同意与脱敏纪律。
- OpenAI API 路线：需用户账号/Key，未启用。真要用时凭据走安全连接流程，不索要明文 Key、不写进环境变量文件；且先确认音频可上云。
- 本机现状（2026-12-13 核）：ffmpeg 在位，whisper/whisperx 未安装——本地路线需先备模型与依赖，别默认已就绪。

## 验收（2026-12-13）

- 部分通过（只读审计）：SKILL.md、`references/api.md`、脚本全文逐行读完，安全结论如上；Muse 等价路径存在性已核（transcribe-recordings 技能与 ffmpeg 在位，whisperx 未装）。
- 未验：原脚本未运行——需 OpenAI Key 才有真实转写，且本次克隆副本被安全机制隔离、禁止运行其中代码，故 `--help`/`--dry-run` 亦未执行；脚本行为结论来自逐行阅读，非运行实测。
