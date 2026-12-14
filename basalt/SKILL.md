# Basalt — 本地大模型推理引擎

Basalt 是面向 NVIDIA Blackwell GPU 的本地大语言模型推理引擎，显存放不下的 MoE 专家权重放系统 RAM，服务端兼容 OpenAI 与 Anthropic API。

官方仓库：https://github.com/jesdga95/basalt
官网：https://basaltllm.com

## 什么时候用

- 有 Blackwell 显卡（sm_120），想在本地跑 Qwen、DeepSeek、Gemma 等大模型并对外提供 API 时。
- 模型是 MoE、显存装不下全部专家，需要把专家溢出到系统 RAM，或可选多 GPU 时。
- 需要 OpenAI / Anthropic 兼容接口给现有客户端、编码工具接入时。
- 支持的模型（README 表格）：Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen3.8-27B、Qwen4-35B-A3B、Qwen3.6-35B-A3B、Hy4-flash、Inkling 2 Mini、ERNIE-5.5-Flash、Gemma 4、GLM-5.3-Flash。多数支持图片与文档（PDF、文本）输入；视频仅 Qwen4-35B-A3B、Qwen3.8-Flash-Next、Qwen3.8-27B 支持。

## 硬件与系统要求

- Linux x86-64（AVX2）或 Windows 10 1903+ x64 + NVIDIA Blackwell GPU（compute capability 12.0）；或 DGX Spark / GB10（Linux Arm64，12.1）；或 RTX Spark 笔记本（Windows on Arm，12.1，CUDA 13.4+）。
- NVIDIA 驱动 R580 或更新，CUDA 13 toolkit（或其 cuBLAS 包），运行时加载 cuBLAS。
- 足够系统 RAM 容纳放不进显存的专家。
- 预编译 Linux 包需 glibc 2.38 与 `GLIBCXX_3.4.32`，Ubuntu 22.04（glibc 2.35）跑不了，需源码构建或容器镜像。
- 源码构建需 CMake 3.30+、Ninja、GCC 13+（Linux）或 Visual Studio 2022+ C++ 工作负载（Windows）。

## 安装方式（仅记录，需用户确认后才装）

预编译包：从 Releases 下载对应平台包，解压后用 uv 建 Python 环境：

```sh
cd basalt-vX.Y.Z-linux-x64
uv sync
```

源码构建（同时建 `.venv`，缺 uv 时自动获取）：

```sh
git clone https://github.com/jesdga95/basalt && cd basalt
cmake --workflow --preset release
# 只构建部分模型示例：
cmake --preset release -DBASALT_MODELS=qwen4exp && cmake --build --preset release
```

## 核心用法

先体检，缺什么会一行指出并给修复办法；`serve` 启动前也会跑同样检查：

```sh
bin/basalt doctor
```

下载模型包示例（Qwen4 NVFP4）：

```sh
hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
```

写 `basalt_config.json`：

```json
{
  "version": 2,
  "models": [{ "model": "models/Qwen4-35B-A3B-NVFP4.basalt", "alias": "qwen4", "gpu": 0, "kv": "int8", "max-context": 8192 }],
  "server": { "port": 8080 }
}
```

启动（Windows 用 `.\bin\basalt.exe serve --config basalt_config.json`）：

```sh
bin/basalt serve --config basalt_config.json
```

控制台打印 `loaded` 表示权重就绪；客户端可查 `http://127.0.0.1:8080/health` 的 `loaded` 字段。发首条消息：

```sh
curl -sS http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"qwen4","messages":[{"role":"user","content":"Reply with the word ready."}],"max_tokens":32,"reasoning_effort":"none"}'
```

## 注意事项 / 限制

- 只支持 Blackwell（sm_120 / sm_121），老架构显卡（如 RTX 4060，sm_89）不在支持范围，不要在该类机器上推荐安装。
- 上下文长度因模型而异（262K 到 1M 不等），以 README 模型表与 `docs/models/` 为准。
- 视频输入需 `--vision` 且机器装有 FFmpeg；视频在聊天消息里像图片一样命名。
- STQ-Trellis（`v8`）包为混合比特率逐专家量化，支持范围有限（README 列 DeepSeek-V4.1-Flash 与 Qwen4-35B-A3B），勿泛化。
- 许可证 MIT；Basalt fork 自 Strata（见 strata 技能）。
