# AutoClip — 长视频一键剪成短视频

## 是什么

AutoClip（https://github.com/zhouxiaoka/autoclip）是开源的 OpusClip 平替：把播客、访谈、课程、直播回放等长视频自动剪成可直接发布的竖屏短片。MIT 协议，免费，无订阅。18k+ stars，作者单人维护，持续更新（当前 v1.6）。

一条输入（链接、本地文件或直播回放）进去，自动完成：找高光时刻 → 追踪说话人并裁成 9:16 → 烧录字幕 → 生成封面、标题和发布文案，适配抖音、小红书、TikTok、Reels、YouTube Shorts、Bilibili。

本地优先：剪辑和渲染全在自己电脑上跑，不上传原片；云端分析只发文字稿，视觉模型只收采样帧；用本地 LLM + Whisper / SenseVoice 可以做到全程离线。也可以接自己的云模型 API（按量计费）。

## 什么时候用

- 有长视频（播客、访谈、讲座、直播回放、游戏直播）想批量拆成短视频发抖音 / 小红书 / TikTok / Shorts 时。
- 想给长视频加竖屏重构、双语字幕、封面和发布文案，但不想手工一刀刀剪时。
- 想让编码 Agent 直接在终端里剪视频时（走 MCP / CLI）。
- 想复刻某个爆款短视频的字幕排版、配色和动效风格时（AI Style Cloner，v1.6 新功能）。

不适合：纯 AI 生成的 10 秒短片（那是 media 生成管线，不需要 AutoClip）；无对白、无字幕源的纯画面素材效果一般，需要开视觉模型辅助。

## 怎么安装

三种用法，选一种即可；只存技能文件，不用现在装。

**1. 桌面 App（最省事，用户在自己 Windows 笔记本上用这个）**

- 去 GitHub Releases 下 `x64-setup.exe`（Windows 10/11）安装，Python 和 FFmpeg 已打包在内。
- 打开设置，选云模型（或启动 Ollama / LM Studio 走本地模型），测试连接后保存；也可以点内置示例零配置先试一把。
- 首次启动 Windows SmartScreen 会拦截未签名安装包：点「更多信息 → 仍要运行」即可；安装包由 GitHub Actions 公开构建，附 SHA-256 校验。

**2. CLI / MCP（给编码 Agent 用）**

- 要求 Python 3.10+（推荐 3.11）和 FFmpeg。
- MCP 服务：`uvx autoclip-mcp` 或 `pip install autoclip-mcp`；技能安装：`npx skills add zhouxiaoka/autoclip`。
- 插件市场：Codex 用 `codex plugin marketplace add zhouxiaoka/autoclip`；Claude Code 用 `/plugin marketplace add zhouxiaoka/autoclip`。
- 常用命令示例：`autoclip produce talk.mp4 --srt talk.srt --platform tiktok --portrait-style podcast --json`；导出成片：`autoclip outputs PROJECT_ID --export-kits`。
- 首次启动 `uvx` 可能超过默认 10 秒超时，官方配置已把 `startup_timeout_sec` 设为 120 秒。

**3. Docker / Web 自托管**

- `git clone` 仓库后 `cp env.example .env`，`mkdir -p data logs uploads`，`docker compose up -d --build`；Web 界面在 `http://localhost:3000`，API 文档在 `http://localhost:8000/docs`。

模型配置要点：设置里选默认模型；想零成本用本地 Ollama / LM Studio + Whisper / SenseVoice；想用中文云端转写可接阿里云百炼 ASR（需自己注册 API key，按量计费）。分析、崩溃上报可在设置里关闭。

## 核心用法

- **常规剪辑**：粘贴视频链接、拖入本地文件，或切到 Live Replay 接 OBS（WebSocket 4455）、Twitch、YouTube、Kick、Discord、本地录制；选目标平台，一键生成。
- **已有字幕最快**：带 SRT 的长视频最省钱省时；官方基准：1 小时 43 分英文访谈 → 7.5 分钟出 10 条，LLM 成本约 ¥0.09；无字幕用本地 Whisper 的 2 小时 52 分中文访谈 → 29.5 分钟出 10 条。
- **AI Style Cloner**：把喜欢的爆款 Short/Reel 拖进去，约 60 秒抽出字体、配色、动效和 3D 纵深，打包成可复用的 `.zip` 模板；再调品牌色和字号，存成 Brand Kit，以后每条自动套用。
- **模板库**：36 个模板（5 个内置 + 31 个可热更新），含 14 个品牌变量旗舰模板和 5 个本地 ONNX 三层 3D 纵深模板（大字从人物身后穿过，CPU 可达 119 FPS）。
- **直播回放与游戏高光**：6 个回放源；OBS 结束直播后自动入队剪辑；游戏高光检测支持 8 秒以上的独立精彩片段。
- **一键换平台**：同一条成片卡片可一键切换目标平台，不丢已导出的版本；封面、标题、发布文案一起生成。
- **平台长度限制**：YouTube 长视频要求 ≥180 秒，短片用 Shorts / TikTok / Bilibili。

## 注意事项

- 只剪自己拥有版权或已获授权的素材；从链接拉取他人视频再发布会涉及版权问题，成片示例页也注明了源版权归原作者。
- 云模型、云 ASR、AI 封面图用的是自己的 API key，按提供商价格计费；先在设置里测通连接再批量跑。
- 字幕、模型连接、FFmpeg、磁盘空间是常见失败点；出不来片先看失败在哪个阶段，再看平台长度限制。
- 桌面端是 Tauri 应用，渲染依赖本机 FFmpeg；笔记本跑长视频转写时留意发热和耗时（2–3 小时视频约半小时）。
- 与本机已有的 ffmpeg-skill 互补：AutoClip 负责「找高光 + 自动成片」，ffmpeg-skill 负责「成片后的精剪、拼接、压制和平台导出」。

## 相关链接

- 仓库：https://github.com/zhouxiaoka/autoclip
- 官网与模板库：https://zhouxiaoka.github.io （模板 gallery、Style Cloner 展示）
- 文档：仓库 README 的 Documentation 表（安装、MCP、多模型配置、FAQ、路线图）
