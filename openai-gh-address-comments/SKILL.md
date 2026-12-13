# OpenAI GH Address Comments — Muse 适配版

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/gh-address-comments （2026-12-13 全量克隆核查仍存在）
- openai/skills 已 deprecated，现行示例在 https://github.com/openai/plugins ；其 `plugins/github` 只有 MCP/app 清单、无 skills 目录，本技能未迁移，仍以原 curated 版为准。
- 许可证：Apache-2.0（技能目录内 LICENSE.txt）。

## 学了什么（自述提炼）
- 三步：先验 `gh auth status` → 跑 scripts/fetch_comments.py 拉评论 → 把评审线程/评论编号汇总、逐条说明修复所需改动，问用户挑哪些处理 → 只修用户选中的。
- scripts/fetch_comments.py（237 行，唯一脚本）：无参数；先 `gh auth status`，再 `gh pr view --json number,headRepositoryOwner,headRepository` 定位当前分支 PR（跨仓 PR 取 head 仓），然后 `gh api graphql`（查询经 stdin 以 `query=@-` 传入）分页拉三类数据：对话评论、评审提交（Approve/Request changes/Comment）、行内评审线程（含 isResolved/isOutdated、文件/行号/diffSide、resolvedBy），每类 first:100 游标翻页至无下一页；结果以 JSON 打到 stdout（pull_request 元信息+三数组）。GraphQL errors 或命令失败直接抛错。

## 安全排查
- 密钥：脚本不读环境变量/Token，凭证全在 gh CLI 自身登录态；不打印凭证。
- 外发：仅向 GitHub API 发只读 GraphQL 查询（owner/repo/number/游标）；评论内容输出到本地 stdout，不发第三方。
- 命令执行：subprocess 以参数列表调用固定命令（gh auth/pr/api），无 shell、无用户输入拼接、无下载代码；owner/repo/number 来自 gh 输出而非外部输入。
- 写文件：脚本不写文件（重定向由调用者决定）。
- 危险点：原技能要求 gh 命令带提权网络（sandbox_permissions=require_escalated）并建议 workflow/repo scopes——Muse 侧不自行提权、不扩 scope；后续“修评论”涉及改代码/回复/Resolve 线程，属写操作。
- 结论：只读脚本本身安全；风险在后续修复与回复环节，须用户逐项确认。

## Muse 适配映射
- 读评论：优先 GitHub 连接器（已连接，读 PR/Issue/评论）；本机亦有 gh CLI，脚本可直接跑于用户仓库克隆目录作只读拉取。
- 回复/Resolve/改代码/推送：须用户确认具体条目与改法后才做，沿用原技能“编号→用户挑→只修选中”的闸门；不批量自动回复。
- 绝不索要/填写 GitHub Token；gh 未登录时提示用户自行 `gh auth login`。

## 沙盒验收（2026-12-13）
- 只读验收：py_compile 通过；用 /tmp 假 gh stub（auth/pr view/graphql 返回罐装 JSON）实跑脚本，正确输出 pull_request 元信息、1 条对话评论、1 条评审线程，分页终止逻辑正常。
- 未改用户任何 GitHub PR/Issue，未用真实凭证拉取。
