# OpenAI GH Fix CI — Muse 适配版

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/gh-fix-ci （2026-12-13 克隆核查仍存在，公开页可达）
- openai/skills 已 deprecated（README 明示、未归档，最后提交 2026-06-23），现行示例迁往 https://github.com/openai/plugins ；其 `plugins/github` 只有 MCP/app 清单、无 skills 目录，本技能未迁移，仍以原 curated 版为准。
- 许可证：Apache-2.0（技能目录内 LICENSE.txt；该仓无仓级许可证、逐技能授权）。

## 学了什么（自述提炼）
- 流程：验 `gh auth status` → 定位 PR（默认当前分支 PR，或用户给编号/URL）→ 只查 GitHub Actions 的失败 check、拉日志摘失败片段 → 汇总（check 名、run URL、日志片段、缺日志明说）→ 出修复计划并等用户明确批准 → 批准后才改代码 → 复查 `gh pr checks`。非 Actions 的外部 CI（如 Buildkite）只报 details URL、不深挖。
- scripts/inspect_pr_checks.py（509 行，唯一脚本）：参数 `--repo/--pr/--max-lines(160)/--context(30)/--json`。先 `git rev-parse` 找仓根、`gh auth status` 验登录；`gh pr checks --json` 拉 check，字段被拒时解析 gh 报错里的 Available fields 自动降级字段集重试；按 conclusion/state/bucket 判失败；从 detailsUrl 正则抽 run/job id（抽不到标 external）；`gh run view --json` 取元数据、`--log` 取日志，日志未就绪（still in progress）时改走 `gh api /repos/<owner>/<repo>/actions/jobs/<job_id>/logs` 取 job 日志（zip 载荷直接报错不解）；从日志末尾向前找第一个失败标记行（error/fail/traceback/panic 等），截上下文窗口作 snippet，另附 tail；有失败时退出码 1（可作自动化门禁），无失败 0。

## 安全排查
- 密钥：脚本不读环境变量/Token，凭证全在 gh CLI 自身登录态；不打印凭证。原技能建议 repo+workflow scopes——Muse 侧不自行扩 scope。
- 外发：仅经 gh 向 GitHub 读 PR check/run 元数据与日志；日志内容只输出到本地 stdout。注意日志可能含 CI 环境打印的敏感信息，汇总时只摘必要片段、不整段转发。
- 命令执行：subprocess 参数列表调用固定命令（git rev-parse、gh auth/pr/run/api/repo view），无 shell 拼接；唯一外部输入 `--pr` 作为单个参数传入，不构成命令注入。无下载代码、无任意命令。
- 写文件：脚本不写文件。后续“实施修复”是技能流程而非脚本行为，属写操作。
- 结论：只读脚本本身安全；风险在批准后的改代码/推送环节，须用户明确批准计划后才做。

## Muse 适配映射
- 查 CI：优先 GitHub 连接器只读查 PR（已连接；其工具集无 Actions check/日志专用工具），check 状态与日志细节以本机 gh CLI 跑 inspect_pr_checks.py 于用户仓库克隆目录补齐——只读、不改 PR。
- 改代码/推送/开 PR：走正常开发流程，沿用原技能闸门——先汇总+计划、用户批准后才实施，不自动修、不自动重跑 workflow。
- 绝不索要/填写 GitHub Token；gh 未登录时提示用户自行 `gh auth login`。

## 沙盒验收（2026-12-13）
- 只读验收：`--help` 正常（参数与默认值如上）；py_compile 通过；单元验证 is_failing（failure/fail 判失败、success 不判）、run/job id 抽取、Buildkite URL 判 external、失败片段截取含 ERROR 行均通过；在非 git 目录运行正确报错退出 1；本机 gh 2.102.0 可用。
- 未改用户任何 GitHub PR/Issue，未用真实凭证拉取日志。
