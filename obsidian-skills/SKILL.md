# Obsidian Skills — 让 Agent 会用 Obsidian

## 是什么

Obsidian Skills（https://github.com/obsidianmd/obsidian-skills）是 Obsidian 官方的 Agent Skills 仓库（MIT 协议，55k+ stars）：教编码 Agent 用 Obsidian 及其开放格式——Markdown、Bases、JSON Canvas。遵循 Agent Skills 开放标准，Claude Code、ChatGPT、Antigravity、Cursor、Copilot、Codex、Muse、OpenCode 等宿主都能装。

Obsidian 本身是免费的本地优先笔记应用：笔记就是本地 Markdown 文件，不锁在任何厂商手里；手机、电脑都能用，支持插件和同步。

包含 7 个技能：

| 技能 | 干什么 |
| --- | --- |
| obsidian-markdown | 写 / 改 Obsidian 风味 Markdown：wikilinks、嵌入、callouts、属性等专属语法 |
| obsidian-bases | 写 / 改 Bases（`.base`）：视图、筛选、公式、汇总——相当于笔记库里的轻量数据库 |
| json-canvas | 写 / 改 JSON Canvas（`.canvas`）：节点、连线、分组、连接关系 |
| obsidian-cli | 用 Obsidian CLI 操作 vault，包括插件和主题开发 |
| obsidian-headless | 命令行同步和发布 vault，不用开桌面 App（服务器 / 云端用） |
| defuddle | 把网页抽成干净的 Markdown，去掉杂乱内容，省 token |
| knap | 用 JSON / CSV 数据渲染 Markdown 模板，可批量生成文件 |

## 什么时候用

- 想把视频脚本、分镜、系列设定、灵感素材沉淀成可检索的本地知识库，而不是散在聊天记录里时。
- 想用 Bases 给素材 / 选题 / 成片做一个轻量数据库（状态、标签、评分、汇总）时。
- 想用 Canvas 把人物关系、剧情线、世界观画成可视化图谱时。
- 想让 Agent 批量整理资料：defuddle 把网页正文抽成 Markdown 存进 vault；knap 按模板批量生成分镜表、选题清单。
- 想在服务器 / 云端同步、发布 vault 而不开桌面 App 时（obsidian-headless）。

不适合：已经在 Google Docs / Notion 里跑顺了、不想换笔记工具时——不必为学而学；只用其中一两个子技能（例如只用 defuddle 抽网页）也可以，不必全套 adopt。

## 怎么安装

只存技能文件，不用现在装。用时按宿主选一种：

- **Claude Code**：`claude plugin marketplace add obsidianmd/obsidian-skills`，再 `claude plugin install obsidian@obsidian-skills`；更新用 `claude plugin update obsidian@obsidian-skills`。
- **ChatGPT / Codex**：从官方插件目录添加 Obsidian；或 `codex plugin marketplace add obsidianmd/obsidian-skills`。
- **Antigravity**：`agy plugin install https://github.com/obsidianmd/obsidian-skills`。
- **Cursor**：从 Cursor Marketplace 安装 Obsidian。
- **Kiro**：`kiro-cli powers install obsidian`。
- **通用（GitHub Copilot、OpenCode 等）**：`npx skills add https://github.com/obsidianmd/obsidian-skills`；或手工把 `plugins/obsidian/skills/` 下的文件夹拷进 Agent 的 skills 目录。
- **Muse**：让 Muse 从 https://github.com/obsidianmd/obsidian-skills 安装；注意 Muse 跑在 Meta 云端，`obsidian-cli` 在云端无效，vault 同步要在云端登录 Obsidian 账号。

Obsidian 本体免费下载，vault 就是本地文件夹；同步可用官方 Sync（付费）或自己用文件夹同步方案。

## 核心用法

- **Markdown 为先**：所有笔记都是纯文本 `.md`，wikilinks 用 `[[笔记名]]` 互联；callouts、属性（properties）用来结构化信息；Agent 写笔记时按 obsidian-markdown 的语法来，别写成普通 Markdown 就完事。
- **Bases 当轻数据库**：选题库、素材库、成片清单用 `.base` 存，视图按状态 / 平台 / 评分筛，公式做汇总；比单独维护表格省事，且和笔记互联。
- **Canvas 画关系**：人物关系、剧情线、系列世界观用 `.canvas` 画节点和连线；适合七界传说这类多人物系列的设定梳理。
- **defuddle 抽网页**：调研时把网页正文抽成干净 Markdown 存进 vault，比整页复制省 token、少噪音。
- **knap 批量生成**：准备好 JSON / CSV（例如 45 镜分镜表），用模板一次渲染成批 Markdown 文件。
- **CLI / 无头**：本机用 obsidian-cli 管 vault、开发插件；云端用 obsidian-headless 同步和发布。

## 注意事项

- Obsidian 的 vault 是本地文件夹，先想好放在哪、怎么备份；换电脑时整个文件夹拷走即可。
- 与 knowledge-organization 技能互补：那个管 Notion / Evernote / Google Docs，这个管 Obsidian 本地库；按「云端协作用 Docs、本地沉淀用 Obsidian」分工即可。
- Bases 是较新的功能，旧 vault 升级前先备份。
- 从网页抽内容进 vault 时注意版权：只存自己要用的摘要和链接，别整篇搬运他人文章。
- 插件只从官方渠道装，别装来路不明的第三方插件（能读你整个 vault）。

## 相关链接

- 仓库：https://github.com/obsidianmd/obsidian-skills
- Obsidian 官网：https://obsidian.md
- Obsidian 帮助（Markdown / Bases / CLI）：https://help.obsidian.md
- JSON Canvas 规范：https://jsoncanvas.org
