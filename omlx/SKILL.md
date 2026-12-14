# oMLX：为 Mac 优化的本地 LLM 推理服务器

一句话：Apple Silicon 上的 LLM 推理服务器，带连续批处理（continuous batching）和分层 KV 缓存（热 RAM + 冷 SSD），可从菜单栏 App 直接管理，Apache-2.0。

官方仓库：https://github.com/jundot/omlx

## 什么时候用

- 在 Mac 本地跑 LLM/VLM/OCR/embedding/reranker，并给 Claude Code、Codex、OpenCode 等工具当后端（OpenAI 与 Anthropic API 兼容）。
- 长上下文编码场景：KV 缓存跨请求复用、上下文中途变化也不丢，SSD 冷层在服务重启后仍可恢复前缀缓存。
- 多模型同服：常用模型 pin 住常驻、重模型按需自动换入，LRU 淘汰 + 每模型 TTL + 总内存上限防 OOM。

## 安装方式（仅记录，需用户确认后才装）

要求：macOS 15.0+（Sequoia）、Python 3.11–3.13、Apple Silicon（M1/M2/M3/M4/M5）。

- macOS App：从 GitHub Releases 下载 `.dmg` 拖进 Applications；含应用内自动更新，并装轻量 CLI shim `~/.omlx/bin/omlx`。
- Homebrew：`brew tap jundot/omlx https://github.com/jundot/omlx` 后 `brew install jundot/omlx/omlx --with-custom-kernel`（原生自定义 kernel 需完整 Xcode；无 Xcode 就不带该参数装）。
- 源码：`git clone https://github.com/jundot/omlx.git && cd omlx && make install`（无 Xcode 用 `make install-no-kernels`）；可选 MCP 支持 `make mcp` 后重启服务加载。

注意 GLM-5.2、MiniMax M3、Qwen3.5 需要原生自定义 kernel，否则静默回落到慢得多的通用路径且更吃内存；无 Xcode 时优先用官方 DMG（预编译 kernel）。验证：`python -c "from omlx.custom_kernels import native_kernel_status; print(native_kernel_status())"`。

## 核心用法

```bash
omlx start        # 后台托管服务（App/Homebrew 安装；崩溃自动重启）
omlx stop
omlx restart
omlx serve --model-dir ~/models   # 前台服务，模型目录自动发现子目录模型
```

- 任意 OpenAI 兼容客户端连 `http://localhost:8000/v1`；内置聊天 UI 在 `http://localhost:8000/admin/chat`，管理面板 `/admin`（监控、模型管理、聊天、benchmark、每模型设置，离线可用）。
- 模型放 `--model-dir` 的子目录（支持两级组织如 `mlx-community/model-name/`，GGUF 一文件一模型走外部引擎）；也可在面板里搜 HuggingFace 直接下载（MLX/GGUF）。
- 常用 `omlx serve` 参数：`--memory-guard safe` 或 `--memory-guard-gb 48`、`--paged-ssd-cache-dir ~/.omlx/cache`、`--hot-cache-max-size 20%`、`--max-concurrent-requests 16`（默认 8）、`--mcp-config mcp.json`、`--hf-endpoint https://hf-mirror.com`、`--api-key <key>`、`--headless`（只要 API 不要 Web UI）。设置持久化到 `~/.omlx/settings.json`，CLI 参数优先。
- API 端点：`POST /v1/chat/completions`、`/v1/completions`、`/v1/messages`（Anthropic）、`/v1/embeddings`、`/v1/rerank`、`GET /v1/models`、`POST /v1/audio/transcriptions`（支持说话人标签的模型可 `response_format=diarized_json`）、`/tokenize`、`/detokenize`。
- 每模型设置（面板改、即时生效）：采样参数、chat template kwargs、TTL、模型别名、类型覆写、profiles（可暴露为 `<model>:<profile>` 独立模型 ID，不额外占内存）。
- 工具调用与结构化输出：支持 mlx-lm 的函数调用格式与 JSON schema 校验、MCP 工具；要求模型 chat template 支持 `tools` 参数，常见家族（Llama/Qwen/DeepSeek/Gemma/GLM/MiniMax/Mistral/Kimi 等）自动识别。
- 集成一键配置：面板里配 OpenClaw/OpenCode/Codex/Hermes Agent/Copilot 等；`omlx launch codex`、`omlx launch copilot`、`omlx launch vibe` 给对应 CLI 全模型目录用 `/model` 切换（各有最低版本要求，如 Codex 0.148+）。

## 注意事项 / 限制

- 仅 Apple Silicon + macOS 15+；Intel Mac / Windows / Linux 本体不可用（多 Mac 分布式推理、Prefill Accelerator 为实验功能，源码构建，另有 Linux CUDA helper）。
- 非 loopback 绑定（如 `--host 0.0.0.0`）必须先设主 API key，否则拒绝启动；“免 key 推理”开关会让能连上的人都能用推理/MCP/联网搜索，管理端点仍要 key。
- SSD 缓存默认上限 `auto` 为（空闲磁盘+已有缓存）的 50%，可用 `--paged-ssd-cache-max-size 20GB` 固定；总内存上限默认系统 RAM-8GB。
- VLM 视频输入需 OpenCV（`opencv-python-headless`）；转录流式不支持，`chunking_strategy` 只能 `auto` 或省略，不支持说话人标签的模型返回 HTTP 400。
- TLS（`--tls-port/--tls-cert/--tls-key`）不能与分布式推理同用；证书须覆盖客户端用的全部域名/IP。
- 日志：服务日志 `$(brew --prefix)/var/log/omlx.log`，应用日志 `~/.omlx/logs/server.log`。
