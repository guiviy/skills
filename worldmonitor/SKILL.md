# World Monitor — 实时全球情报仪表盘

World Monitor 是实时全球情报仪表盘：AI 新闻聚合、地缘政治监控与基础设施追踪，统一在一个态势感知界面里。

官方仓库：https://github.com/koala73/worldmonitor
官方站点：https://www.worldmonitor.app （另有 tech、finance、commodity、happy、energy 变体站；不要把 fork 冒充官方站）

## 什么时候用

- 想一眼看全球新闻、地缘冲突、市场、军事航班、网络、气候、预测市场等实时信号时。
- 需要国家不稳定指数（CII）：README 称提供 31 个 Tier-1 国家的实时 CII v14 分数、等级与约 24 小时变动。
- 需要程序化接入：REST API、MCP server、CLI、Python/Ruby/Go 等 SDK 给脚本或 Agent 用时。
- 只想快速看、不装东西：直接用网页版，或终端仪表盘 `npx worldmonitor`（README 称无需 API key）。

## 使用形态（README）

| 形态 | 获取方式 |
|---|---|
| Web 应用 | worldmonitor.app 及各变体站 |
| 桌面应用（Tauri） | Windows / macOS / Linux 下载，一个二进制内切换变体 |
| 终端仪表盘 | `npx worldmonitor`（世界地图、新闻、市场、冲突、军机、网络、气候、预测市场、直播 TV，支持鼠标与配色主题） |
| CLI | `npm install -g worldmonitor` 或 `brew install worldmonitor`（别名 `wm`） |
| SDK | `pip install worldmonitor-sdk`、`npm install worldmonitor`、`gem install worldmonitor`、`go get github.com/koala73/worldmonitor/sdk/go`、`cargo add worldmonitor` |
| MCP server | `https://worldmonitor.app/mcp` |

## 安装方式（仅记录，需用户确认后才装）

自托管全栈（Docker：仪表盘、Redis、AIS relay、种子公开数据），装完开 `localhost:3000`，API key 可选：

```bash
curl -fsSL https://www.worldmonitor.app/install.sh | bash
# 选项经 bash -s -- 传入：--dir、--port、--no-seed、--no-build
```

本地开发（需 Node.js 24，`.nvmrc` 锁定；旧 Node 会让 `npm install` 报错）：

```bash
git clone https://github.com/koala73/worldmonitor.git
cd worldmonitor
npm install
npm run dev
```

变体开发：`npm run dev:tech` / `dev:finance` / `dev:commodity` / `dev:happy` / `dev:energy`。端口可用 `.env.local` 的 `DEV_PORT` 改；无环境变量也可跑，特定数据源可能需要凭据（见 `.env.example`）。

## 核心用法

CLI 示例（README）：

```sh
npx worldmonitor tools          # 列出全部 MCP 工具（无需 key）
worldmonitor risk IR --api-key wm_xxx
```

程序化接入：

- MCP：`https://worldmonitor.app/mcp`（Streamable HTTP）；`tools/list` 公开，`tools/call` 需 `X-WorldMonitor-Key` 头或 OAuth；API key 在 worldmonitor.app/pro 获取。
- REST API：基址 `https://api.worldmonitor.app`，OpenAPI 规格在 `https://worldmonitor.app/openapi.yaml`。
- 本地 AI：可用 Ollama 跑全部功能、无需 API key（README 功能列表）。
- Agent 发现文件：`llms.txt`、`.well-known/agent-skills/index.json`、`.well-known/api-catalog`。

## 注意事项 / 限制

- 许可证 AGPL-3.0-only：自托管/商用须遵守 copyleft 与源码开放义务；闭源专有使用或官方品牌权利需另行商业/商标许可。
- 远程一键安装脚本执行前需用户确认；技能文件只记录不代跑。
- 数据来自多家上游聚合（地缘、金融、能源、气候、航空、网络、军事、基础设施、新闻），引用具体数字时注明来源与时效，不要当一手事实。
- 技术栈（README）：Vanilla TypeScript + Vite、globe.gl/Three.js、deck.gl/MapLibre、Tauri 2、Redis 缓存等。
