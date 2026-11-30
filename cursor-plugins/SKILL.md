# Cursor Plugins — Cursor 官方插件规范与市场仓库

## 是什么

cursor/plugins（https://github.com/cursor/plugins ，Cursor 官方，MIT）是 Cursor 编辑器的**官方插件规范 + 官方插件市场索引**仓库：它一边定义插件格式，一边收录经 Cursor 团队人工审核的官方插件（市场条目 150+，其中多数是连接第三方 SaaS 的 MCP 连接器，少数是 Cursor 自家的技能型插件）。

一个插件是可分发的打包单元，可混合包含：**rules（规则）、skills（技能）、agents（子 Agent）、commands（命令）、MCP 服务器、hooks（钩子）**。两种清单格式并存：

- **Cursor Plugins**：清单在 `.cursor-plugin/plugin.json`，可带规则、命令、钩子等 Cursor 专属组件。
- **Agent Plugins**：遵循开放的 Agent Plugins 标准，清单为根目录 `plugin.json`，主要打包可移植的 skills 与 MCP 服务器（Claude Code 也能装其中的一部分——仓库另有 `.claude-plugin/marketplace.json`，目前收录少量插件）。

仓库自带的第一方技能型插件里值得看的：`cursor-team-kit`（18 个技能：loop-on-ci、fix-ci、review-and-ship、new-branch-and-pr、fix-merge-conflicts、weekly-review 等）、`thermos`（双子 Agent 并行严审：安全/正确性 + 代码质量）、`orchestrate`（把任务分发给 Cursor 云端 Agent）、`advisor`、`ralph-loop`、`continual-learning`（把学到的偏好写回 AGENTS.md）、`pstack`（大型技能包）。

## 什么时候用

- 用 Cursor 开发、想给它装官方审核过的插件（连 GitHub、Linear、Sentry、Datadog、各类 SaaS，或装 team-kit 这类工作流技能）时。
- 想自己写一个 Cursor 插件分发给团队时：照仓库里的规范和样例写 `plugin.json`，或把自己的仓库导入成团队市场。
- 做插件生态调研时：市场索引 `marketplace.json` 是权威清单，比第三方目录站可靠。

不适合：不用 Cursor 的人——用户当前不用 Cursor（此前轮次已确认），本技能属储备知识；真要用其中的技能，优先看它有没有 Claude Code 侧的市场条目，或直接借鉴其 SKILL.md 写法。

## 怎么安装

只存技能文件，不用现在装。

**在 Cursor 里装插件**

- 聊天里输入 `/add-plugin <插件名>`，或在 **Customize（设置 → Plugins）** 里点 Install，或去 https://cursor.com/marketplace 浏览后点「Add to Cursor」。
- 社区插件与更多 MCP 去 cursor.directory 找（非官方审核，装前自己把关）。

**团队市场（Teams / Enterprise）**

Dashboard → Plugins & MCPs → Add Marketplace → Import from Repo，粘贴 Git 仓库地址（GitHub / GitLab / Bitbucket / Azure DevOps），团队成员即可共用。

**给 Claude Code 装**

仓库的 `.claude-plugin/marketplace.json` 只收录极少数插件（如 origin-apps、pstack）；单个技能也可以用 `npx skills add cursor/plugins --skill <技能名>` 单独取。

## 核心用法

- **先分清两种插件**：要规则/命令/钩子选 Cursor Plugins 格式；只要可移植技能 + MCP 选 Agent Plugins 格式。
- **写自己的插件**：目录里放清单（声明名称、版本、最低客户端版本 `minClientVersions`）+ 按需放 `skills/`、`rules/`、`mcp.json` 等；升级就是改 JSON、回滚就是 git revert——没有版本化的发布产物。
- **挑插件先看性质**：150+ 条目里绝大多数是「薄连接器」（指向某家 SaaS 的远程 MCP），没有那家服务的账号装了也没用；真正自带工作流的是十几个第一方技能包，优先看 team-kit、thermos、orchestrate。
- **最低版本门槛**：不少插件要求 Cursor 3.13+，个别要 3.19 / 3.22，装不上先查版本。

## 注意事项

- 第三方连接器会要求对应服务的账号与权限，有的会向你索取凭据——只从官方市场装，凭据只填到服务商自己的授权页。
- 仓库根目录没有 LICENSE 文件（README 声明 MIT），引用其代码时留意这一点。
- 第三方审计曾发现市场里存在「列了但当前客户端装不了」的条目（清单里对某些客户端禁用），装前以 Customize 页的实际可装状态为准。
- 插件经人工审核上架不等于行为担保：带 hooks 的插件能在你的机器上跑脚本，装陌生插件前先看它的 hooks 和 mcp.json 指向哪里。

## 相关链接

- 仓库：https://github.com/cursor/plugins
- 官方文档：https://cursor.com/docs/plugins
- 市场：https://cursor.com/marketplace
