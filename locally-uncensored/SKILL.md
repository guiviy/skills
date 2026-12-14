# Locally Uncensored

一站式本地 AI 工作室桌面应用：聊天、图片、视频、编码 agent 同在一个应用里，本地模式全部在本机运行。

官方仓库：https://github.com/PurpleDoubleD/locally-uncensored
官网：https://locallyuncensored.com

## 什么时候用

- 想在自己电脑上跑本地 AI，又不想碰终端、Docker、配置文件。
- 需要聊天 + 生图/生视频 + 编码 agent 一体化，而不是装一堆工具拼起来。
- 已有 Ollama、LM Studio 等本地引擎，想在一个界面里统一调用并复用已存模型。
- 硬件不够跑大模型时，可选 LU Cloud 在托管 GPU 上跑（付费，见下）。

## 安装方式（需用户确认后才装）

从 Releases 取最新构建：https://github.com/PurpleDoubleD/locally-uncensored/releases/latest

- Windows 10/11：`setup.exe`（NSIS，推荐）或 `.msi`
- Linux：`.AppImage`、`.deb`、`.rpm`
- macOS 14+（Apple Silicon，Beta）：`.dmg`；Intel Mac 不支持
- Android 7.0+（arm64）：`.apk`（不在 Play Store，官网文件直装，README 给了 SHA-256 校验值）

三步上手：装好后首启向导检测已有 AI 引擎，没有就一键装；同理自动处理 ComfyUI（生图/视频）；模型管理器标注哪些模型适配你的硬件、一键下载，并可链接 Ollama/LM Studio 已存模型不复制。

从源码构建（开发用）：

```bash
git clone https://github.com/PurpleDoubleD/locally-uncensored.git
cd locally-uncensored
npm install
npm run dev          # browser dev mode
npm run tauri build  # desktop binary
```

## 核心用法

- **Chat**：本地模型聊天、看图问答、与自己文档对话（本地索引）、语音输入与朗读、跨对话记忆、personas、可导入 ChatGPT/Claude/Gemini 导出；长对话自动把旧轮次折叠成摘要。
- **Create**：本机 GPU 上经自动安装/修复/更新的 ComfyUI 做文生图、编辑/图生图（mask inpainting）、去背景、视频、图片动效、延长片段、motion control、talking character、音乐；Character Studio 在本机训练角色并放入本地 LoRA 文件夹；LoRA picker 实时读文件夹，产物进 gallery。Upscale 与 Erase Object 为云端 lane。
- **Code**：编码 agent 建仓库地图、只改指定行、应用前先看 diff、跑测试读失败、typed git 工具、项目规则放 `.lurules`；Ask/Plan/Bypass 模式；Settings 里的 Local API 把本地模型放到一个带 token 的 OpenAI 兼容地址。
- **Agent**：网页搜索与抓取、文件读写、shell、代码执行、截图、生图/视频、可加自己的 MCP server；长任务丢后台 agent；每次工具调用过权限门，只读运行保持只读。
- **Voice（Beta）**：与所选聊天模型语音对话，识别/合成/轮次都在本机（英文、15 种声音），可打断；仅本地模式。
- **Computer control（Beta）**：模型看屏操作鼠标键盘，默认关、每新聊天先问、动作逐个确认（除非设为 autonomous session）；不碰终端、密码管理器、密码字段；发送/购买/删除需用户点击。
- **远程**：手机经 LAN 或 Cloudflare tunnel 访问，QR+passcode 配对，默认关；双模型并排对比、本机 benchmark。

## 硬件与模型

- 聊天：多数 8 GB RAM 的 PC 可跑（3B 模型无 GPU 亦可；8B 在 6 GB 显卡上舒适）。
- 图片需 6–8 GB VRAM 起，大视频模型 12 GB+；模型管理器下载前标注适配性。
- README 列了推荐的文本/图片/视频模型及下载体积、VRAM（如 Juggernaut XL V9 6–8 GB、Wan 2.1 1.3B 8–10 GB、Wan 2.1 14B FP8 12+ GB）。
- 自带引擎检测：Ollama、LM Studio、Jan、GPT4All、KoboldCpp、llama.cpp、vLLM、LocalAI、text-generation-webui、TabbyAPI、Aphrodite、SGLang；也可自带 LU Engine。
- 云端 provider 可选、自带 key：OpenAI、Anthropic、OpenRouter、Groq、Together、DeepSeek、Mistral 或任意 OpenAI 兼容地址。

## 注意事项/限制

- 免费开源 AGPL-3.0，本地使用无需账号；本地模式下载模型后可离线，无 analytics、无崩溃报告（联网用途 README 在 Privacy 处列明）。
- 可选 LU Cloud 为付费：€15 信用包（无订阅）或 Hosted €19/月；本地模式始终免费。切云端前需用户确认花钱。
- Windows 安装器尚无代码签名证书，SmartScreen 蓝框属预期；部分杀软误报，README 给了校验方法（SECURITY.md）。
- macOS 为 Beta：README 注明只在一台 Mac 上跑过，Remote Access 与自动更新未确认；Mac 上生图/视频不走 ComfyUI。
- 无头服务器不适合：是带窗口的桌面应用，需要图形会话；无 `--host` 参数。Local API 网络可达模式端口 8129（绑所有接口、需 token），远程完整窗口端口 11435。
- 经 Cloudflare 的远程访问非端到端加密，Cloudflare 可读流量（README 原话）；LAN 内直连则不经第三方。
- 前沿云模型在最难推理上仍更强（README 自述）；技术栈 Tauri v2 + Rust + React 19。
