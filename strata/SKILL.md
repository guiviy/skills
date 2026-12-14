# Strata — 本地 AI 桌面 / 终端应用

Strata 是免费开源的本地 AI 应用，在自己电脑上聊天、写代码、处理图片，无需账号；桌面应用与终端应用两种形态。

官方仓库：https://github.com/Niko1221/Strata

## 什么时候用

- 想在本地跑大模型（聊天/编码/图片），不想注册账号、不想依赖云 API 时。
- 想把本地模型接给编码工具：README 列 Claude Code、Codex CLI、OpenCode、oh-my-pi、pi.dev、Hermes Agent、OpenClaw 等，经 OpenAI / Anthropic 兼容 API 接入。
- 显卡显存不大但想跑 35B 级 MoE：README 称各模型包可在 6 GiB 显卡或 16 GiB 内存的 Mac 上起步，内存越大越快（Inkling 2 Mini 称 4 GiB 显卡可起步）。
- 与 Basalt 的关系：Basalt fork 自 Strata；Strata 硬件覆盖更广（见下），Basalt 专注 Blackwell。

## 支持的模型（README）

- Qwen4-35B-A3B：Strata Compact 11.49 GB（面向 12 GiB 显卡）、Balanced 22.64 GB（24 GiB）、Ultra 28.08 GB（32 GiB），另有 Unsloth 量化包。
- Qwen3.8-Flash-Next：推荐 ISTA-DASLab，其次 Unsloth 等多家 GGUF。
- Tencent Hy4-Flash：SQ-64 / SQ-96 / SQ-128，数字为目标系统 RAM（GiB）。
- Qwen3.6-35B-A3B、Ornith-1.5-35B-A3B：Unsloth / Ornith AI 量化包。
- Inkling 2 Mini：Strata SQ-20 / SQ-15 / SQ-10 等。
- 官方推荐顺序：优先 ISTA-DASLab，其次 Unsloth 与其他提供方（在兼容模型适配时）。

## 硬件支持（README）

- NVIDIA GeForce RTX 20 / 30 / 40 / 50 系列
- AMD Radeon RX 7700 / 7800 / 7900、RX 9060 / 9070、AI PRO R9700；RX 6800 / 6900 为实验性
- Intel Arc（Linux）、Apple Silicon M1 或更新、AMD Ryzen AI Max（Strix Halo）、NVIDIA DGX Spark（Linux）

## 安装方式（仅记录，需用户确认后才装）

桌面应用：从 Releases 下载对应系统安装包（Windows `.exe`、Linux `.AppImage`、macOS arm64 `.dmg`），安装后选模型即可聊天；首次启动会下载适配显卡的引擎。

终端应用，Linux / Mac：

```sh
curl -fsSL --connect-timeout 15 --max-time 120 https://github.com/Niko1221/Strata/releases/latest/download/install.sh -o install.sh && sh install.sh
```

Windows PowerShell：

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

Windows 装完后新开终端。另有源码构建与 Docker 方式（README 链 `docs/SOURCE_INSTALL.md`、`docs/DOCKER.md`）。

## 核心用法

```sh
strata launch    # 按提示下载并启动模型
strata connect   # 查看各编码工具的接入说明
```

桌面应用内为聊天、文件与实时预览同窗；终端应用可监控模型活动、速度、内存与最近请求。

## 注意事项 / 限制

- 模型包体积大（十几到几十 GB），下载与磁盘空间先确认；按显存/RAM 选包，不确定时看 README 链的 `docs/MODELS.md` 按内存选型。
- RX 6800 / 6900 仅实验性支持，Intel Arc 仅 Linux，勿泛化承诺。
- 安装脚本是远程脚本（`curl ... | sh` / `irm ... | iex`），执行前需用户确认，技能文件只记录不代跑。
- 许可证 MIT；模型各有其许可证（README 链 credits 页）。
