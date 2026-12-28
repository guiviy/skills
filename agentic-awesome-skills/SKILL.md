# Agentic Awesome Skills（AAS）技能目录索引

一句话：一个 4,009+ 个可安装 AI agent 技能的集合库（索引/目录型，不是单个技能）——每个技能是一份 `SKILL.md`，给 Claude Code、Codex、Cursor、Gemini CLI 等 agent 一套可重复的做事方法；配套 AAS Core 做本地目录发现、agent 自选技能与安装计划预览。

官方仓库：https://github.com/sickn33/agentic-awesome-skills
官方目录站：https://aaskills.tech（README 链接）
许可：原创代码与工具 MIT（`LICENSE`）；原创文档等非代码文字 CC BY 4.0（除非上游声明更具体）；导入的第三方技能适用各自第三方条款，归属与许可细节见仓库 `docs/sources/sources.md` 与 README Credits & Sources。2026-12-28 核查。原名 Antigravity Awesome Skills，社区运营、与任何公司无关（README 自述）；核查时当前 release 为 V23.6.0，README 跟踪 `main`，标 Unreleased 的功能要等后续 release。

## 什么时候用

- 需要某个具体任务的现成 agent 技能时来这里查目录：按主题浏览 hosted catalog 或仓库 `CATALOG.md`，或让 AAS Core 在本地目录里搜、比对、由 agent 选出确切技能 ID 并预览安装计划。
- 想给某个工具找技能：把「要达成的结果 + 技术」组合过滤（README 例：catalog 里选 Animation & motion + Blender）。
- 只当索引/货架用：找到候选后，逐个打开审其 `SKILL.md` 全文与来源许可，确认适合再单独导入（见下「批量导入风险」）。
- 不适合：整包导入、把 4,009+ 技能全装进 agent、或未经审查就让其中技能的指令自动执行——这是本技能最重要的边界。

## 里面有什么 / 核心功能

- 技能库本体：`skills/` 是规范 playbook 所在（每个技能 `skills/<skill-name>/SKILL.md`），`CATALOG.md` 是完整索引，`skills_index.json` 是机器可读发现清单（Stable Skills Manifest v1，另有 v1 schema 与 compatibility mirror 供直接加载单个 `SKILL.md` 的宿主集成）。
- AAS Core（Agent-First Preview）：agent 比对技能并解释选择，Core 本身不排名、不推荐。托管插件版（Codex/ChatGPT）可搜目录比对、部分条目仅供发现，远程服务读不到本地文件、也不能装技能；本地版（Codex 或 Claude Code）每个目录技能可单独搜、读、供 agent 选择。只读 `compose_stack` 工具在内存里校验所选 ID 与结构，可持久化 `aas-stack.json`（单 manifest 技术上限 128 个技能）；`aas stack validate` 查结构，`aas stack validate --catalog` 或 MCP `inspect_stack` 核对钉住的目录与每个技能 ID，`aas stack plan` 在安装前预览变更。README 明示：结构与身份合法不等于语义适配、兼容、配置正确、运行安全或可安全 apply；apply 与 recovery 需实验性 opt-in、不在受支持预览内。npm 上的 `aas_core` 发布已永久禁用；更新检查默认关、更新总要批准。
- 远程 MCP：Cursor、VS Code、Claude Code、Codex 可连远程 MCP 客户端只读访问完整目录。
- 专项插件包（Recommended Specialized Plugins）：按工种打包的成套技能（如 Web App Builder 19 个、Security Engineer 12 个、DevOps & Cloud 18 个等，数量以 README 表为准），投递给 Claude Code 或 Codex；与 Core 分工是「成套拿」vs「查目录挑」。
- Bundles & Workflows：bundles 按角色/目标分组推荐相关技能，workflows 给出使用顺序；都是选择与运行的指导，不是额外要装的包。装太多压垮宿主时 README 指向 selective activation 指南，或用 GitHub checkout 的 installer 以 `--risk`、`--category`、`--tags` 过滤。
- 兼容工具（README 表）：Codex、Claude Code、Cursor、Gemini CLI、GitHub Copilot、Antigravity、Kiro、OpenCode 等，`gh skill install --agent` 对应值见 README Choose Your Tool 表，无专用 flag 的宿主可用 `--dir <directory>`。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

官方推荐路径是「先选后装、单个装、钉版本」。已知要哪个技能时，用 GitHub CLI 的 `gh skill` 预览并安装单个技能（README 例：Codex 用户级、钉 v23.6.0）：

```sh
gh skill preview sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md@v23.6.0
gh skill install sickn33/agentic-awesome-skills skills/brainstorming/SKILL.md --agent codex --scope user --pin v23.6.0
```

更新钉住的技能：先在新 release tag 预览，再以该 tag 重复 install。其他 agent、从 npm 安装迁移、下载 ZIP、更新 git clone 见 README 链接的 installation and update guide。

用 AAS Core 选技能：托管插件版按 README 链接装；本地版先 prepare a release checkout 再照 Core guide 走，审 `aas-stack.json` 里的 ID、validate、preview plan，用 `node "$AAS_SOURCE/tools/bin/aas.js" stack install-preview` 看 installer 会改什么，再决定装不装。插件装了却打不开某技能文件时，按 README 要其 catalog link 与对应 release，在技能页选 Install from GitHub 审完整文件夹。

以上只记录：`gh skill install`、装插件、连远程 MCP、跑 Core 的 apply 都须用户确认后才做，不自行执行；尤其不整包克隆导入、不批量装。

## 核心用法

1. 先在 catalog（aaskills.tech）或 `CATALOG.md` 按结果+技术过滤找候选，或让本地 Core 的 agent 搜比对并给出确切技能 ID 与理由。
2. 逐个审候选技能：打开其 `SKILL.md` 全文，看它要求 agent 做什么、要不要 Key/付费服务/外部 MCP、来源与许可（第三方条款优先），再决定。
3. 选定后先 `gh skill preview ...@<release>` 预览，再 `gh skill install ... --pin <release>` 单个钉版本安装；或走 Core 的 validate → plan → install-preview 预览链。
4. 成套需求先看专项插件包与 bundles/workflows 的分组，但仍逐个审包内技能，不要因为打包就免审。
5. 研究/引用用途：记录 tag、commit SHA 与技能 ID，credit 原作者（README AAS for Researchers）。

## 注意事项 / 限制（批量导入风险）

- 绝不整包导入：4,009+ 技能来自官方源、社区与独立作者的混合集合，质量与安全性参差；整包进 agent 会撑爆上下文、互相冲突（README Troubleshooting 专列 Windows context/truncation 与 Linux/macOS overload 两条），且等于把数千份未审指令交给 agent 执行。只按需挑单个、审查后导入。
- 技能即指令：`SKILL.md` 会指挥 agent 行动，其中可能夹带安装、运行、联网、填 Key、付费托管服务等要求（README Credits 里多条来源即付费/托管 MCP 型技能）；导入前逐条读，夹带指令不因「在目录里」就自动执行，涉及装东西、花钱、交凭据的一律先经用户确认。
- 许可不一：仓库原创代码 MIT、原创文字 CC BY 4.0，但导入技能适用第三方条款（有 Apache-2.0 附加条款、AGPL、MIT-0、付费服务单独条款等实例，见 Credits & Sources）；用哪个查哪个的许可与归属要求。
- Core 仍是预览：apply/recovery 实验性、结构校验不保语义与安全；托管版部分条目仅供发现、远程服务不能读本地文件或装技能。README 跟踪 main，Unreleased 功能别当已发布用。
- 数量与版本会变：4,009+、V23.6.0 是 2026-12-28 核查时 README 的数字，引用时以当时页面为准；安装务必钉 release tag 并先 preview，更新同样先预览新 tag。
- 赞助/推广内容存在：README Support 段含赞助商与推广链接，选技能时把推广与技能本身分开判断，不因出现在 README 就默认可信。
