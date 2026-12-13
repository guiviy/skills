# OpenAI Cloudflare Deploy — 产品选型决策树（Muse 适配）

核查日期：2026-12-13。来源：`openai/skills` 的 `skills/.curated/cloudflare-deploy`（该仓库已 deprecated，README 指向 `openai/plugins`；现行对应物为 plugins 里的 Cloudflare 插件，含 9 个技能 + 官方 Cloudflare API MCP，MIT）。本目录仍在旧仓库可读，许可证 Apache-2.0。结构：只有 SKILL.md + `references/`（约 45 个产品参考目录，如 workers/kv/d1/r2/pages/durable-objects/wrangler 等），**无 scripts/**。

## 学到的核心方法

它不是部署脚本，而是一张**产品选型索引**：先用决策树定产品，再按需加载对应 reference，避免把全部文档塞进上下文。

- 跑代码：边缘函数→Workers；全栈+Git 部署→Pages；有状态/实时协调→Durable Objects；长流程→Workflows；容器→Containers；多租户→Workers for Platforms；定时→Cron Triggers；轻量改 HTTP→Snippets。
- 存数据：KV（配置/会话/缓存）、D1（SQLite）或 Hyperdrive（接已有 Postgres/MySQL）、R2（对象存储）、Queues、Vectorize、DO storage（强一致）、Secrets Store。
- AI：Workers AI、Vectorize、Agents SDK、AI Gateway、AI Search。
- 网络/安全/媒体：Tunnel、Spectrum、Turnstile、WAF、Images、Stream、Browser Rendering 等各有 reference。
- IaC：Pulumi / Terraform / REST API 三选一。
- 部署前先验认证：`npx wrangler whoami`；本地 OAuth `wrangler login`，CI 用 `CLOUDFLARE_API_TOKEN` 环境变量。部署可能要几分钟，超时要给足。

## 安全排查

- 无打包脚本，风险在它指导执行的命令本身：`wrangler deploy` / `wrangler pages deploy` / `npm run deploy` 是**真实上线操作**，会覆盖线上 Worker/Pages；`npx wrangler` 会从 npm 下载并执行代码（供应链面）。
- 认证面：OAuth 登录或 `CLOUDFLARE_API_TOKEN`。Token 权限过大（账号级）时一次误操作影响全部 zone/Worker；必须最小权限、按 zone 收窄。
- 原技能建议沙箱拦网络时以提权方式重跑部署——在 Muse 里**不照搬**：提权/放行走 Muse 自己的权限流程，且部署前先向用户确认目标 Worker/zone 与将覆盖的内容。
- references 数量多、更新快，里面的限额/价格/参数可能过期；引用具体数字前查 Cloudflare 现行文档，不凭 reference 旧文下结论。

## Muse 适配映射与分工

- **真部署**：走已有路线——`custom.cloudflare` 连接器（`~/workspace/custom-connectors/custom.cloudflare/`，含 `bin/deploy_aivorka_worker.py`）+ 技能 `~/workspace/custom-skills/cloudflare_worker_deploy`（API 部署、部署前读现行脚本与绑定、部署后回读验证、密钥只经注册连接）。本文件不替代它。
- **本文件的增量**：选型决策树。用户问「这个该用 KV 还是 D1 / Workers 还是 Pages」时用上表；定完产品再回到连接器路线实施。
- 注意：`custom.cloudflare/CONNECTOR.md` 目前仍是未填的模板（2026-12-13 核查），真正可用的是 bin 下的 helper 与已注册连接；引用连接器文档时别把模板占位符当事实。
- wrangler CLI 路线在 Muse 里默认不用：它要求本地登录态或明文环境变量 Token，与「密钥只存注册连接」的既定规则冲突。确需 wrangler 时由用户本人登录，Token 不进聊天/文件/命令参数。
- 需用户账号/Key 的部分：Cloudflare 账号已由用户本人持有并已连接；本技能不新增索要。

## 验收（2026-12-13）

- 部分通过（只读 + 配置 dry-run）：SKILL.md 全文已读、references 目录清单已核、无 scripts 可跑；自写样例 `wrangler.toml`（name/main/compatibility_date/vars）生成后用 TOML 解析校验通过。**未登录、未真部署**（按任务边界），wrangler 本体未安装验证。
