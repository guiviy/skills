# icm-architect（ICM 工作区设计）

一句话：一个 agent skill，把任意流程/想法/问题设计成 ICM workspace，或把已有文件夹/repo/vault 重构成 ICM。

官方仓库：https://github.com/RinDig/icm-architect
论文：Interpretable Context Methodology: Folder Structure as Agent Architecture
（arXiv:2603.16021，Van Clief & McDermott）；社区：Clief Notes（Skool）。
许可：MIT。遵循开放 Agent Skills 格式（agentskills.io）。

## 核心思想

ICM 用结构替代编排代码：编号文件夹承载顺序（sequencing），层级承载上下文作用域
（context scoping），纯 markdown 文件承载状态。一个 agent 在正确时刻读对文件，
即可做多 agent 框架的事；人打开任意文件夹就能看到系统当前状态。
产物是纯文件夹 + markdown，入口文件 `AGENTS.md`（多数 agent 默认读这个名字）；
找别的文件名的工具给一行指针指向它，不依赖任何单一厂商。

## 什么时候用

- 用户说 "ICM this"、"structure this for agents"、"build me a workspace for X"。
- 要把一个重复流程（有阶段、有检查、稳定部分与每轮变化部分）沉淀成 agent 可执行的工作区。
- 已有文件夹/repo/vault 混乱，想重构成 agent 友好、人可审计的结构。
- 不想写多 agent 编排代码，希望状态全部落在文件里、可版本管理。

## 两种模式

- **Build**：从用户对工作的描述里抽出已存在的结构（阶段、检查、stable vs per-run），
  选一种 form，搭能承载它的最小 workspace。
- **Restructure**：审计现有文件夹，把每个文件分类（catalog / contract / factory / product / dead），
  找出谁指向它，提出 migration map 待批准，再迁移并验证。迁移前必须先给方案等批准。

## 三个原语与五种 form

原语：
- **sequence**：编号步骤，每步输出是下一步输入。
- **shelf**：一文件夹同形状文件。
- **catalog**：一个小文件向下指向。

form（原语的配方，可嵌套）：
- Pipeline、Record library、Knowledge bundle、Context map、System map。
- Knowledge bundle 可由 transcripts 与 research 构建，且每条引用都要对照原文核验。

## 质量门

- 每步以一个 **check** 结尾（人、脚本或小模型），错误在被下一步放大前被拦下。
- 每个结果过 **walk test**：一个无记忆的 agent 必须仅凭文件就能定向、行动、汇报状态。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

文件夹名必须保持 `icm-architect`（skill 名须与文件夹名一致），放进对应 agent 的 skills 目录：
- Codex：`~/.agents/skills/`（全局）或 repo 内 `.agents/skills/`
- Gemini CLI：`~/.gemini/skills/` 或 `~/.agents/skills/`，或 `gemini skills install` + 本 repo Git URL
- Hermes Agent：`~/.hermes/skills/`，或在 config 的 `skills.external_dirs` 列 `~/.agents/skills`
- Claude Code：`~/.claude/skills/` 或项目内 `.claude/skills/`
- Claude apps：把文件夹本身 zip（文件夹即 zip 根），在 Customize → Skills 上传
- Cursor / GitHub Copilot 等：放该客户端的 skills 文件夹
- 其他 agent/模型：把文件夹给它说 "use this skill"，或粘贴 `SKILL.md` 再逐个给它指向的文件

一份 `~/.agents/skills/` 副本可同时服务 Codex 与 Gemini CLI，Hermes 也可指向它。

## 仓库内部结构

- `SKILL.md`：方法本体，先加载，由它路由到其余文件。
- `references/`：细节，只在某步需要时读。
- `assets/templates/`：workspace 复制用的空白 starter。
- `scripts/`：可选的标准库 Python 3，workspace 复制到 `_tools/`；检查链接与输入路径是否可达、
  把 workspace 画成交互图、生成索引、核对引用与原文。无 shell 的 agent 可跳过。

## 注意事项/限制

- 本技能是方法/结构设计，不执行被设计流程本身的业务动作。
- Restructure 涉及移动用户文件：先出 migration map 等批准，不要直接搬。
- 兼容性取决于目标 agent 是否读 `SKILL.md`；不支持时用粘贴全文的降级方式。
- README 未给出脚本的具体命令名/参数，要用 `scripts/` 时先读仓库内文件，不要编造。
