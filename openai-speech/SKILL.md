# OpenAI Speech（文本转语音）— Muse 适配版

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/speech （2026-12-13 核查仍存在）
- openai/skills 仓库 README 已标注 deprecated，现行示例迁往 https://github.com/openai/plugins ；speech 本身仍留在原 curated 目录。
- 许可证：Apache-2.0（技能目录内 LICENSE.txt）。

## 学了什么（原技能要点，自述提炼）
- 用途：旁白/配音、IVR 提示、无障碍朗读、批量语音生成；单条 vs 批量（JSONL）先分流。
- 默认模型 gpt-4o-mini-tts-2025-12-15、默认音色 cedar（更亮选 marin）、内置 13 音色、格式 mp3/opus/aac/flac/wav/pcm、语速 0.25–4.0、单请求 ≤4096 字符、批量限速 ≤50 rpm。
- 指令增强：把用户方向整理成短标签规格（Voice Affect/Tone/Pacing/Emotion/Pronunciation/Pauses/Emphasis/Delivery，4–8 行），不改写原文、不发明人设/口音；迭代一次只改一个变量。
- 分场景模板：narration、voiceover、ivr、accessibility 各有默认音色/语速/模板；须向终端用户披露 AI 生成语音；自定义音色不在范围。
- 脚本 scripts/text_to_speech.py（528 行）：子命令 speak / speak-batch / list-voices；校验音色/格式/语速/长度；tts-1 系自动丢弃 instructions；瞬时错误重试（退避/Retry-After）；批量按 rpm 节流、每 job 可覆盖 model/voice/format/speed/instructions/out，绝对 out 路径被收敛到 out-dir 内；已存在输出默认拒绝覆盖（--force 才覆盖）；--dry-run 只打印 payload 不调 API。

## 安全排查
- 密钥：只读环境变量 OPENAI_API_KEY（存在性检查 + OpenAI SDK 自行读取），不打印、不写文件；原技能明确禁止用户在聊天贴 Key。
- 外发：文本与 instructions 经 OpenAI SDK 发往 OpenAI Audio API（POST /v1/audio/speech），这是功能本身；敏感文本先确认再外发。
- 命令/下载：无任意命令执行、无下载代码；依赖 openai 包需另行安装（uv/pip），安装前须用户同意。
- 写文件：仅写 --out/--out-dir 指定音频（自动建父目录）；批量相对路径可含子目录，仍在 out-dir 下。
- 危险参数：--force 覆盖、--model 任意字符串（可换更贵模型，注意成本）、references/codex-network.md 建议放宽沙盒/审批——Muse 环境不照搬该建议。
- 结论：脚本本身干净，主要风险是 Key 管理、文本外发与 API 费用。

## Muse 适配映射
- 首选 Muse spoken_audio 技能（/opt/muse/skills/spoken-audio/，/opt/hatch/bin/tts）：无需 OpenAI Key，支持中文等 25 种语言、多说话人脚本；原技能的指令增强/分场景模板/一次一变量迭代法可直接借用。
- 本地离线/克隆音色：VoiceStudio（~/.local/bin/VoiceStudio，默认 OmniVoice 引擎，随用随起、无常驻）。
- 原 OpenAI 路径仅在用户自备 Key 且明确要求时启用；绝不索要/填写密钥，Key 由用户自行设环境变量或走安全连接流程。

## 沙盒验收（2026-12-13）
- py_compile 通过；--help 正常；list-voices 输出 13 音色；speak --dry-run（无 Key）正确打印 payload 并提示 Would write，未调 API。未跑真实合成（需 OpenAI Key）。
- Muse 等价路径：/opt/hatch/bin/tts 存在且 --help 正常（speak/synthesize-script/voices）；VoiceStudio 二进制存在（273MB，可执行）。按任务要求只查可用性，未真合成长音频。
