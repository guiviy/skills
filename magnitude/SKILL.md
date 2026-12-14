# Magnitude 本地推理引擎

一句话：开源推理引擎，把大模型摊到 GPU、内存和 SSD 上，在普通 Mac/PC 上跑强大的开放模型。

官方仓库：https://github.com/magnitudedev/magnitude
官网/下载：https://magnitude.dev/download ；文档：https://docs.magnitude.dev
许可：Apache 2.0，免费、本地、私有（README 称无 token 费用，模型下载后无需联网/API key）。

## 什么时候用

- 想在自己硬件上跑比显存/内存还大的开放模型，尤其是超稀疏 MoE 模型。
- 想给已有 coding agent 接一个本地模型后端，替代云端 API 费用、保隐私。
- 硬件是 Apple Silicon、NVIDIA、AMD、Intel GPU，或只有 CPU（macOS/Linux/Windows）。
- 需要并发 agent：README 称其为 concurrent agents 设计，KV 内存可伸缩、共享 prefix cache。
- 不适合：只想调云端 API、不愿下载模型权重，或模型家族不在支持列表内（先查 magnitude.dev/models）。

## 原理要点（README）

- MoE 模型拆成数百个 experts，每 token 只激活约 5%。
- 分层存放：GPU VRAM 放共享层与最常用 experts，系统 RAM 放次常用层，NVMe SSD 放其余。
- 每 token 预测并预取 upcoming experts：SSD → RAM → VRAM，在 GPU 需要前到位。
- 下载模型时按你的确切芯片自动编译/调优 kernels，并配最佳 speculative decoding drafter。
- 自动按机器配置，无需 flags 或手动调参；会先 profile 机器并推荐适合的模型再下载。
- SSD 流式读取是只读的，README 称零闪存磨损；用 direct uncached reads 而非 OS swap；
  会话空闲时动态缩小 KV 内存，保持电脑响应。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

桌面安装包（magnitude.dev/download 或仓库 README 链接）：
- macOS：Apple silicon / Intel 的 `.dmg`
- Windows：x64 / ARM 安装程序
- Linux x64：`.deb` / `.rpm` / `.pkg.tar.zst`（pacman）；Linux ARM64：`.deb` / `.rpm`

仅 CLI（服务器场景）：
```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
```
Docker 安装见文档 https://docs.magnitude.dev/installation/docker ；
CLI-only 见 https://docs.magnitude.dev/installation/cli-only 。

升级注意：Desktop 0.3.21 / 0.3.22 应用内更新会失败，需下载最新安装包原地升级，
模型、聊天和设置会保留。

## 核心用法

1. 装好后先让它 profile 本机，按推荐选模型，避免盲目下大模型。
2. 模型：支持家族内的任意 Hugging Face GGUF（含 fine-tunes 与他人 quants）；
   官方为热门 open-weight 家族写了优化 kernels，推荐列表见 https://magnitude.dev/models 。
3. 接 agent：一键连接 Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Cline；
   其他工具走 OpenAI-compatible API。
4. 性能预期：VRAM 至少要装得下模型 active experts；VRAM/RAM 能缓存的 experts 越多越快，
   更快的 NVMe（如 PCIe 5.0）加速溢出到磁盘的部分。基准见 https://magnitude.dev/benchmarks 。

## 注意事项/限制

- README 未给出具体 CLI 子命令、端口、配置文件格式——要用时查 docs.magnitude.dev，不要编造。
- 不是所有 GGUF 都行：须在 supported family 内，先核对 models 页。
- 速度取决于分层缓存命中与 SSD 速度，溢出越多越慢；纯 CPU 可跑但预期要放低。
- 安装脚本是 `curl | sh` / `irm | iex` 形式，执行前须用户明确确认；本技能只记录，不执行。
- 隐私边界：prompt/文件/模型留在本机（README 声明）；接外部 agent 时注意该 agent 自身的数据去向。
