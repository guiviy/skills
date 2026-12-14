# OpenWorker

本地优先的桌面 AI 协作者应用，外加可嵌入自有应用的 agent harness SDK。

官方仓库：https://github.com/andrewyng/openworker
官网：https://openworker.com

## 什么时候用

- 想在本机用 AI 做调研、写作、审代码、整理文件，并跨 GitHub、Slack、邮件、日历等工具干活。
- 想自带模型：云端 provider 的 key，或本地 Ollama 等兼容服务，不想被单一厂商绑定。
- 需要审批、审计记录和沙箱来管住 agent 动作时。
- 开发者想给自己的桌面/Web 应用加 agent 能力（agent loop、工具调用、审批、流式输出、持久会话），用 harness SDK。
- 终端里组项目团队：`workerbots`，或 `workerbots solo` 直接编码聊天（详见仓库 `workerbots/README.md`）。

## 安装方式（需用户确认后才装）

桌面应用（open beta，自动更新）：

- macOS（Apple Silicon，macOS 12+，已签名公证）：https://download.openworker.com/mac
- Windows 10/11（x64）：https://download.openworker.com/windows
  - README 注明 Windows 构建尚未代码签名，SmartScreen 会警告，签名进行中。

打开应用后添加模型 key，或指向 Ollama，即可开始。

SDK（TypeScript，npm）：

```sh
npm install @openworkerai/harness-sdk
```

也可以把 Rust engine 嵌入应用；SDK 细节看仓库 `harness/README.md`。

从源码跑桌面应用（开发用，前置 Python 3.10+、Node 20+、桌面壳需 Rust 工具链）：

```shell
git clone https://github.com/andrewyng/openworker
cd openworker
bash packaging/setup_dev_env.sh
.venv/bin/python -m coworker.server.run --cwd ~/some/project --port 8765
# 第二个终端
cd surfaces/gui
npm install
npm run dev
```

完整桌面应用把最后一步换成 `npm run tauri dev`（在 `surfaces/gui/` 下）。

## 核心用法

- 选模型：**Settings → Models & Keys** 连接 OpenAI、Anthropic、Google Gemini、OpenRouter 等，或本地 Ollama、LM Studio、llama.cpp、vLLM。
- 选工作文件夹后直接提需求，例如让它读会议笔记生成 `brief.md`，写入前先审批。
- 跨工具协作：连接 GitHub、Slack、邮件、日历等；通过 MCP 添加工具。
- 从 Slack 委派：@OpenWorker，任务在本机桌面跑，结果回帖到线程。
- 定时任务：晨间简报、周报等重复工作可排程，并保留 transcript 供复查。
- 安全审查类 specialist coworkers 先行发布：扫代码与依赖、审云配置、查事件，修复方案复扫后再审批。

## 治理与隐私

- 审批分层：危险不可逆操作永远人工；动作默认需审批，可逐步升级为常驻规则/配置 allowlist，均可撤销。
- auto-approve 模式下 reviewer 模型放行常规动作、不确定的上报；多次拒绝触发熔断交还控制。
- 审计：每次工具调用记录审批来源（自动/人工/拒绝）及 reviewer 理由，随对话持久保存。
- 沙箱：命令与文件工具可跑在 NVIDIA OpenShell 沙箱（一 agent 一 Linux 容器，只含会话文件夹、无 key、网络 allowlist）；macOS 用系统沙箱，Windows 用看不到用户 profile 的隐藏本地账号。
- 无人值守运行不自批：请求停在 inbox 等人处理。
- local-first：agent loop、对话、connector token、模型 key 都在本机 secret store；唯一云端件是 broker OAuth 握手的小服务；也可不登录、用手动凭据/API key 用 connectors。

## 注意事项/限制

- 桌面应用处于 open beta，粗糙边角在打磨中，问题走 GitHub Issues。
- Windows 版未签名，SmartScreen 警告属预期（README 原话）。
- reviewer 判断不是保证，兜底靠 hard floors 与审计记录。
- 源码模式独立 server 在 `<state-dir>/sidecar-8765.token` 生成单次 token，直接调 API 用 `X-OpenWorker-Token` 头；桌面应用用内存 token 不落盘。
- 仓库布局：`coworker/` Python 后端、`harness/` Rust runtime 与 SDK、`surfaces/gui/` React+Tauri、`stt/` 语音转写 sidecar。
- 桌面引擎基于 aisuite；许可证 MIT。
