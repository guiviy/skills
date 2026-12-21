# OpenAI Plugins 仓库总览（Codex 插件示例集）

一句话：OpenAI 官方精选的 Codex 插件示例仓库，把技能、MCP 配置、命令、hooks 等打包成可分发的插件；本技能只做仓库级索引，不重复本地已学的 20 个 openai-* 单项细节。

官方仓库：https://github.com/openai/plugins
许可：未查明——2026-12-21 核查时仓库根目录无 LICENSE 文件、README 未写许可、GitHub 页面未显示 License 字段。不要默认按 Apache-2.0 / MIT 复制分发；各插件目录内如有自己的许可文件（如 figma 系受 Figma 条款约束，见本地 openai-figma-implement-design 记录），以该插件内文件为准。

## 什么时候用

- 想给 Codex 找现成插件示例、或照官方结构自己写一个 Codex 插件时，先看这里。
- 判断某个旧 openai/skills 单项技能现在迁到哪、还在不在时，用本索引定位，再去读对应单项技能。
- 需要「技能 + MCP + 命令/hooks」打包形态的参考（marketplace 清单怎么写）时。
- 不适合：直接当生产产品装——README 自称 curated collection of Codex plugin examples（示例集）；涉及 Figma、Notion、Netlify 等第三方服务的插件，还需要对应账号与权限。

## 仓库结构（README，2026-12-21 核查）

- 每个插件在 `plugins/<name>/`，必需 `.codex-plugin/plugin.json` 清单。
- 可选配套面：`skills/`、`.app.json`、`.mcp.json`、插件级 `agents/`、`commands/`、`hooks.json`、`assets/` 及其他支撑文件。
- 默认 marketplace 清单在 `.agents/plugins/marketplace.json`，指向标准 `plugins/` 目录；API key 登录用户另有 `.agents/plugins/api_marketplace.json`。
- 根目录只有 `.agents/`、`.github/`、`plugins/`、`.gitignore`、`README.md`（核查时）；README 很短，不含完整插件清单、安装命令与系统要求。

## README 点名的较丰富示例（按类别）

- 设计：`plugins/figma`——`use_figma`、Code to Canvas、Code Connect、设计系统规则。
- 知识/协作：`plugins/notion`——规划、研究、会议、知识沉淀；`plugins/google-slides` 为技能+MCP 打包的公开示例之一。
- 平台构建：`plugins/build-ios-apps`（SwiftUI 实现、重构、性能、调试）、`plugins/build-macos-apps`（SwiftUI/AppKit 工作流、build/run/debug 循环、打包指导）、`plugins/build-web-apps`（部署、UI、支付、数据库工作流）、`plugins/expo`（Expo 与 React Native、SDK 升级、EAS 工作流、Codex Run actions）。
- 部署/媒体打包：`plugins/netlify`、`plugins/remotion`——与 google-slides 一起被 README 列为「additional public skill- and MCP-backed plugin bundles」。
- 以上只是 README 高亮项，不是全清单；全清单要查仓库 `plugins/` 目录与两个 marketplace.json，本技能未逐项核实，不编造总数。

## 与 openai/skills 的迁移关系（本地 2026-12-13 核查记录）

- `openai/skills` 已 deprecated（未归档），其 README 指向现行仓库 `openai/plugins`；旧形态是 `skills/.curated/<name>` 单技能，新形态是 `plugins/<name>/` 插件打包（技能只是其中一个配套面）。
- 本地已学 20 个 openai-* 单项（~/workspace/custom-skills/openai-*/）：build-web-apps、cloudflare-deploy、doc、figma、figma-implement-design、gh-address-comments、gh-fix-ci、linear、netlify-deploy、notion-meeting-intelligence、notion-research-documentation、notion-spec-to-implementation、pdf、render-deploy、sentry、sora、speech、spreadsheet、transcribe、vercel-deploy。单项用法看各自 SKILL.md，本文件不重复。
- 已确认下架/无对应项的（本地记录，2026-12-13）：sora（产品与 API 已关，勿再调用）、doc、spreadsheet（plugins 中无同名技能，只有 google-drive 等近亲，非同一技能）。其余单项有的已迁入 plugins（如 figma、linear、build-web-apps），有的在旧仓仍可读但 plugins 对应项未确认（如 pdf、transcribe）——用前先看该单项文件头部的来源与现状。
- 许可不可类推：旧仓 curated 技能多为 Apache-2.0，但 figma 系例外；plugins 仓整体许可未查明（见上）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

- README 未给出安装命令。不要照第三方站点写的 `npx codex-marketplace add ...` 之类命令自行执行——那不是官方 README 内容。
- 已知入口只有两个 marketplace 清单文件（`.agents/plugins/marketplace.json` 与 API key 版 `api_marketplace.json`）；具体怎么在 Codex 里添加 marketplace / 安装插件，需查 Codex 官方文档后再定，且须用户确认后才装。
- 本技能只记录结构与索引，不安装、不填 Key、不连第三方账号。

## 核心用法

1. 先在本索引按类别定位插件（设计/知识/平台构建/部署媒体），再去仓库对应 `plugins/<name>/` 读其 `.codex-plugin/plugin.json` 与 `skills/` 内容。
2. 本地已有对应 openai-* 单项技能的，优先用单项技能文件（已做 Muse 适配与安全排查），不要直接搬插件里的脚本来跑。
3. 自己写 Codex 插件时照结构抄：`plugins/<name>/.codex-plugin/plugin.json` 必需，其余配套面按需加；marketplace 清单放 `.agents/plugins/marketplace.json`。
4. 判断旧技能存废：先查本地单项文件头，再核对 plugins 仓是否仍有同名目录；查不到就按「无对应项」处理，不要找第三方副本顶替。

## 注意事项/限制

- 许可未查明：复制、分发、商用前必须先核对仓库及各插件目录内的许可文件。
- README 信息量小：无完整清单、无安装命令、无版本/兼容说明；这些都要查仓库内文件或 Codex 官方文档，不要编造。
- 插件可能带 `.mcp.json`（连外部服务）、`hooks.json`（自动执行）、`commands/`——启用前逐项审，涉及账号/Key 的先经用户确认。
- 仓库内容更新快（核查时 318 commits、默认分支 main、无 Release/Tag）；引用具体插件前重新核对现状，旧记录可能过期。
