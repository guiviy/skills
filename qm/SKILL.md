# QM — 团队用的多人 Agent 中枢（Slack + Web）

## 是什么

QM（https://github.com/yc-software/qm）是 Y Combinator（`yc-software`）的开源（MIT）、自托管、常驻 AI Agent 系统，口号："Multiplayer agent harness for teams. In Slack and on the web." 为团队而非个人设计：每个人有独立工作区（各自的记忆、文件、密钥视图、权限、定时任务、Web 应用、持久沙箱），也能在 Slack 频道、群聊、项目里和 Agent 协作。跑在自己的云上、用自己的模型和 key——README 明确拿它和 ChatGPT Dots、Grok Bot 这类跑在厂商云上、用厂商模型的托管常驻 Agent 对比。

仓库数据（2026-12-07 核实）：公开，2026-07-29 创建，约 16,423 stars，2,035 forks，2,738 commits，42 releases，MIT，主分支 `main`。

## 什么时候用

- 团队/组织想在 Slack + Web 上有一个共用的常驻 Agent，自己掌控、用自己的模型和 key 时。
- 做内部应用、按计划分拣收件箱、在仓库里工作（测试、PR、CI）、在共享频道里跟进项目时。
- **不适合**单人个人助手——整个部署假定是组织级部署，没有简单的「装上就聊天」的个人模式。

## 怎么安装 / 使用

标准部署不用检出源码。推荐做法是让编码 Agent 按仓库部署指南走（"Let's deploy https://github.com/yc-software/qm"），或在一个空的组织私有仓库里跑：

```bash
npm exec --yes --package=@yc-software/qm@latest -- \
  qm init . --org <slug> --target <aws|render|fly>
npm install
```

- `qm init` 生成部署目录（含 `deployment.md` 与 `.codex/skills/deploy-qm/` Agent 技能），然后一步步走基础设施、Web 登录、连接器凭证、可选 Slack、部署、在线验证。
- Render 还要加 `--repo <url> --branch <name>`。
- README 点名的一键式托管：DigitalOcean、E2B、Render、Superserve。完全托管选项：Agent 37（agent37.com）。大公司可通过链接的表单申请托管版。
- 改 QM 本身的源码 fork 路径：`npm ci`，然后 `node cli/bin/qm.ts check|plan|up --config <部署目录>/qm.config.jsonc`（加 `--build-from .` 从源码构建）。
- 本地开发：`npm run dev-instance:web` / `:slack` / `:both`（要真实的 Postgres + 真实模型才能完整跑）。

**要求（README 核实）**：Node 24.15+（README 徽章）、npm 包 `@yc-software/qm`、**必须有 Postgres**（`DATABASE_URL`）——核心、测试、会话、记忆、队列全在上面。登录默认用内置 `auth` broker 发一次性邮件链接，所以需要管理员邮箱、已验证的发件人、Resend key 或 SMTP 凭证（或去掉 `"auth"` 改用外部 IdP，重定向地址须 exactly 是 `<publicUrl>/auth/callback`）。自己的模型 API key（Pi 可跑多家提供商的模型——具体提供商清单未从 README 核实，见 `docs/model-gateway.md` / `docs/ollama.md`，本地模型走 Ollama）。

## 核心功能

- 个人 + 共享作用域；Slack 与 Web 应用之间同一身份/配置。
- 管理员控制：组织级配置、安全/共享姿态、可用模型。
- Web 应用：搭自定义内部应用，发布给指定的人。
- 共享技能：按作用域归属、可授权共享、管理员把关组织级推广、可从 git 仓库导入技能包。
- 后台工作：定时任务（crons）、监视（watches）、入站 webhook，人不在时也继续跑。
- 架构：Node + Fastify 上的无头 TypeScript 核心；Agent 循环经 Pi；Postgres 存会话/记忆/队列；每个作用域一个持久沙箱（durable computer）；Slack 插件经 Bolt；Web UI 用 Vite + Lit；部署目录集中放团队的配置/工具/技能/基础设施，由 `qm` CLI 管理。
- 安全：三种姿态——Strict（每次工具调用都要人工批准）、Auto（默认；屏蔽私有网络访问）、Dangerous（无批准门，筛查仅观察）。内容筛查（`securityScreen.mode`：off/observe/enforce）给外部内容分类；命令策略允许管理员设批准规则/硬拒绝（如递归删除、破坏性 SQL）。共享姿态 Isolated vs Open。全部操作有审计；Agent 用用户的凭证/权限行动。威胁模型见 `SECURITY.md`。

## 注意事项

- **团队/组织级部署，不是个人安装**——要自己的云账号（AWS/Render/Fly.io）、Postgres、模型 key、邮件发送；有真实运维负担和云成本（金额未核实）。
- **提供商在 init 时锁定**——换提供商要重新初始化一个空目录。
- `qm init` **不生成**部署 CI，仓库里也没有生产部署工作流。
- 源码 fork 要持续维护：上游用 `update-qm` 同步、保留合并祖先；冲突是常态。
- 项目很年轻（2026 年 7 月创建），代码变动快（2,738 commits）；文档指向独立文档站 labs.ycombinator.com/qm——本站内容未核实。
- 贡献只接受人类写的文本提案（放 `adrs/`），不接受代码 PR；漏洞须私下报告。
- Agent 用用户的凭证行动——安全模型明确「和本地编码 Agent（OpenCode/Codex/Claude Code）一样」，姿态选择很重要；已知限制见 `SECURITY.md`（未通读全文，细节未核实）。

## 相关链接

- 仓库：https://github.com/yc-software/qm
- 文档站：https://labs.ycombinator.com/qm
- 入门：https://github.com/yc-software/qm/blob/main/docs/getting-started.md
- CLI：https://github.com/yc-software/qm/blob/main/cli/README.md
- npm：https://www.npmjs.com/package/@yc-software/qm
- 安全：https://github.com/yc-software/qm/blob/main/SECURITY.md
- 托管选项：https://www.agent37.com
