# Unsloth

在本机运行和训练模型的桌面应用/工具链：LLM、扩散、embedding、音频等模型，支持微调与导出部署。

官方仓库：https://github.com/unslothai/unsloth
文档：https://unsloth.ai/docs

## 什么时候用

- 在自己机器上跑本地模型，并给 Claude Code、Codex 等 agent 用（工具调用、代码执行、MCP）。
- 微调 LLM/扩散/TTS/embedding：LoRA、QLoRA、全量微调、预训练、RL/GRPO/DPO、FP8；README 称训练快 2×、省 70% VRAM 且无精度损失。
- 把训好的模型导出 GGUF、NVFP4、FP8 等格式部署。
- 从 PDF/CSV/DOCX 做数据集（Data Recipes）；本地搜索/RAG、浏览器与 computer use。
- 硬件多样时：Windows/Linux/WSL/macOS，多 GPU，NVIDIA/AMD/Intel GPU、CPU、Vulkan 后端。

## 安装方式（需用户确认后才装）

三种形态：Unsloth Desktop（桌面应用，推荐）、Unsloth Studio（Web UI）、Unsloth Core（代码版）。

Desktop 从 https://unsloth.ai/download 或 GitHub Releases 取对应平台安装包（Windows exe、macOS dmg、Ubuntu deb、Linux AppImage 等）。

Studio 手动装：

```bash
# macOS, Linux, WSL
curl -fsSL https://unsloth.ai/install.sh | sh
# Homebrew
brew install --cask unsloth
```

Windows：`irm https://unsloth.ai/install.ps1 | iex`，或 Winget `winget install --id UnslothAI.Unsloth -e`（端点防护拦 irm 时用）。

Docker 镜像 `unsloth/unsloth`（AMD 用 `unsloth/unsloth-rocm`，仅 notebook 用 `:core` tag），GPU 配置见官方 Docker 指南。

Core（代码版，Linux/WSL 示例）：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv unsloth_env --python 3.13
source unsloth_env/bin/activate
uv pip install unsloth --torch-backend=auto
```

Windows Core 需先 `uv pip install torchao` 再装 unsloth，否则会静默解析到旧版（README 原话）。

注：`curl | sh`、`irm | iex` 类一键脚本执行前必须经用户确认，并优先核对来源。

## 核心用法

启动 Studio：

`unsloth studio` 启动；`--secure` 生成 Cloudflare HTTPS 公网链接；`-H 0.0.0.0 -p 8888` 指定监听；`unsloth studio reset-password` 重置密码。

Unsloth Start 一条命令把 agent 接到本地模型：

```bash
unsloth start claude --model unsloth/Qwen4-35B-A3B-GGUF:UD-IQ4_XS
unsloth start claude --lean      # 小上下文模型做常规编辑
```

支持的 agent 命令：`claude`、`codex`、`vscode`、`dsh`、`opencode`、`hermes`、`pi`、`openclaw`（如 `unsloth start codex`）。

- API：OpenAI 兼容 API 对外服务模型；也可连接 ChatGPT/Codex 订阅、Claude 与云 provider。
- 远程/LAN：LAN 访问在 `Settings > API keys > LAN access`；Desktop 本地端口用环境变量 `UNSLOTH_DESKTOP_PORT`（默认 8888，范围 1024–65515，改后完全重启）。
- 反向代理/自有域名：设 `UNSLOTH_STUDIO_PROXY_HOSTS` 允许主机名列表后重启 Desktop。
- 自有证书 HTTPS：`UNSLOTH_STUDIO_SSL_CERTFILE` + `UNSLOTH_STUDIO_SSL_KEYFILE` 后启动 `unsloth studio`。
- 免费 notebook：README 列了 Colab/Kaggle 训练 notebook（Studio、GRPO、TTS、embedding、Vision 等），加数据集、跑、部署。

## 注意事项/限制

- 对外暴露（`--secure`、`--cloudflare`、非 loopback `-H`）时服务端工具默认开，务必保管密码，或用 `--disable-tools`；无头启动可用 `UNSLOTH_STUDIO_PASSWORD` 环境变量设密码。
- Codex lean 模式需 Codex 0.147.0 或更新。
- 安装器选项经环境变量传，如 `UNSLOTH_NO_TORCH=1` 跳过 PyTorch（仅聊天：GGUF，Apple Silicon 加 MLX）、`UNSLOTH_STUDIO_HOME` 指定安装位置、`UNSLOTH_SKIP_AUTOSTART=1` 跳过装后启动提示。
- AMD/Intel/DGX Spark/Blackwell 有各自官方指南，照指南装，不要套 NVIDIA 路径。
- 删模型文件：模型搜索里的删除图标，或清 Hugging Face 缓存目录（`~/.cache/huggingface/hub/`，Windows 为 `%USERPROFILE%\.cache\huggingface\hub\`）。
- 双许可证：Core 包 Apache 2.0，Studio UI 等可选组件 AGPL-3.0。
- 具体模型支持与训练参数以 https://unsloth.ai/docs 为准，README 的速度/显存数字为官方宣称。
