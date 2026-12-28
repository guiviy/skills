# Reverse API Engineer（rae）把网站逆向成类型化 API 客户端

一句话：对没有官方 API 的网站，说清你想要什么，自己浏览或让 agent 浏览，rae（Reverse API Engineer）读取页面背后的请求、写出你所用语言的客户端并验证它能跑。

官方仓库：https://github.com/kalil0321/reverse-api-engineer
官方文档：https://reverseapi.dev（README 链接的 Quick start / Docs）
许可：MIT（GitHub 仓库页标注 MIT License，README 亦链接 MIT license，2026-12-28 核查）。

## 什么时候用

- 目标网站没有官方 API，但你想用代码稳定取它的数据：描述需求，浏览一遍（或让 agent 浏览），拿到可 import、可提交、可改的客户端代码，而不是一次性抓取结果。
- 已有 Claude Code / Codex / Cursor / OpenCode / Copilot 等 agent 账号，想在本机复用它们做这件事（README：Runs on your machine, with the agents you already use）。
- 不适合：网站已有官方 API 时优先用官方 API；需要绕过登录/付费墙/站点条款的取数不要用它——它录的是你正常浏览发出的请求，生成客户端不等于获得使用授权，站点条款与频率限制仍要自己遵守。

## 里面有什么 / 核心功能

- 两种浏览方式：manual 模式你自己在 Chrome 里浏览，rae 记录每一步背后的请求；agent 模式由 rae 代为浏览，无窗口（headless）时除 Node.js 外无需额外配置（官方 Quick start）。
- 生成客户端并自检：rae 读录制、写客户端并试跑；默认 Python，产物形如 `scripts/open_jobs/` 下的 `api_client.py` + `README.md`，答复末尾给出所在文件夹。缺字段可在同一对话里补要求（如「add the salary」）。
- 类型化客户端：仓库定位为「typed API client」；具体支持哪些目标语言以官方文档为准，README 只说「in your language」、Quick start 只演示 Python 默认，不要凭记忆列语言清单。
- 凭据保护：README 称 rae 默认对模型隐藏已识别的凭据（hides recognized credentials from the model by default）；`purge` 命令用于删除保存的录制与对话。
- 仓库结构：`skills/reverse-api-engineer`（技能本体）、`src/reverse_api`、`examples/`、`tests/`、`website/`；README 有英文、简体中文、Türkçe 三版。

## 安装方式（照 README 与官方文档记录，需用户确认后才装，勿自行执行）

前置：Python 3.11 或更高。README 与官方安装页一致：

```sh
uv tool install reverse-api-engineer
reverse-api-engineer
```

连接 agent：默认 Claude，用已有 Claude Code 登录或 `ANTHROPIC_API_KEY`；换其他 agent 在 `/settings` 里选。部分 agent 需额外包（官方安装页表）：Claude、OpenCode、Cursor、agy、Hermes 无需额外 Python 包；Codex 用 `uv tool install "reverse-api-engineer[codex]"`，Copilot、Antigravity 同理换 `[copilot]`、`[antigravity]`。

浏览器准备：manual 模式需装 Google Chrome（没有 Chrome 时可装 Playwright Chromium 变体，命令见官方安装页 Without Google Chrome 段）；agent 模式需 Node.js 20.19 或更高（含 npm），`--headless` 即可，用自己的 Chrome 则要开 remote debugging。

系统支持（官方安装页）：macOS（Apple silicon）与 Linux；64 位 Windows 为 best effort、无保证；Intel Mac 与 32 位 Windows 不支持。

更新：`uv tool upgrade reverse-api-engineer`（或 `pip install -U reverse-api-engineer`）。源码安装见官方安装页 From source 段。

以上只记录：`uv tool install` 装包、填 API Key、开浏览器 remote debugging 都须用户确认后才做，不自行执行、不代填 Key。

## 核心用法

1. 启动 `reverse-api-engineer`，对话在上、输入栏在下，输入 `/` 看命令。
2. manual 模式：按 `Shift+Tab` 一次从 agent 切到 manual，输入需求（如官方示例 `all the open jobs, with title, team and location`）；首次会问用哪个浏览器，选 `rae` 即用独立 Chrome（保留自己的登录态）。
3. 在打开的 Chrome 页输入目标站地址，像平时一样搜索、翻页、打开条目；rae 记录请求，浏览完关窗口。
4. 等它生成并验证客户端，按答复给的文件夹取代码；不满意在同一对话继续提修改。
5. 复跑历史任务：`/history` 查每次运行的 ID，任意目录执行 `reverse-api-engineer run <id>`（官方示例 ID 形如 `abc123def456`）。
6. agent 模式（官方示例）：
```sh
reverse-api-engineer agent --headless -u https://example.com/jobs \
  -p "All the open jobs, with title, team and location"
```
7. 装好后自检环境（不真正启动）：`reverse-api-engineer agent --headless --dry-run -p "All the open jobs"`。
8. 清理：用 `purge` 删除保存的录制与对话（具体参数查官方文档）。

## 注意事项 / 限制

- 录制里含你登录态下的请求：虽称默认对模型隐藏已识别凭据，仍应把录制与生成代码当敏感文件管理，用完 `purge`；不要把含凭据的产物提交到公开仓库。
- 生成的客户端依赖目标站当前请求形态，站点改版、签名/反爬变化都可能使其失效；README 未承诺长期稳定，失效时重新录制生成。
- Windows 仅 best effort、Intel Mac 不支持（见上）；agent 模式依赖 Node.js 20.19+，manual 依赖 Chrome。
- 用哪个 agent 就消耗哪个 agent 的账号额度（默认 Claude Code 登录或 `ANTHROPIC_API_KEY`）；装前先确认成本归属。
- README 与 Quick start 未列全命令与参数：`purge`、`run`、`/settings` 之外的用法查官方文档 https://reverseapi.dev，不要编造。
