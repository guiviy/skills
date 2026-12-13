# OpenAI Render Deploy — Muse 适配版（只学流程，未启用）

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/render-deploy （2026-12-13 全量克隆核查仍存在）
- openai/skills 已 deprecated，现行示例在 https://github.com/openai/plugins ；plugins 内无 render 插件（有 cloudflare/vercel/supabase 等），本技能未迁移，仍以原 curated 版为准。
- 许可证：Apache-2.0（技能目录内 LICENSE.txt）。

## 学了什么（自述提炼）
- 两条 Git-backed 路线：Blueprint（生成 render.yaml 入仓、Dashboard deeplink `dashboard.render.com/blueprint/new?repo=<HTTPS仓URL>` 一键 Apply）与 Direct Creation（Render MCP 直创单服务）；预构建 Docker 镜像只能走 Dashboard/API（MCP 不支持，Blueprint 可用 `runtime: image` 但仍需 Git 仓放 render.yaml）。无 Git remote 先停下让用户建仓或改镜像路线。
- 选型启发：单服务+无库+简单 env → MCP 直创；多服务/数据库/Key Value/cron/worker/monorepo/IaC → Blueprint，不确定默认 Blueprint。
- Blueprint 规范（references/ 10 篇 + assets/ 6 模板：docker/go-api/nextjs-postgres/node-express/python-django/static-site）：服务类型 web/worker/cron/static/pserv；默认 `plan: free`；env 五种来源——硬编码、generateValue 生成、sync:false 用户在 Dashboard 填、fromDatabase/fromService 引用、env group；先 `render blueprints validate` 校验、commit+push 后再点 deeplink。
- 部署后核查：deploy 状态 live、健康端点 200、扫 error 日志、查指标、确认绑 `0.0.0.0:$PORT`；排障看 references/error-patterns 与 troubleshooting-basics。无 scripts/，纯指令+模板。

## 安全排查
- 密钥：技能引导用户自备 RENDER_API_KEY（env var 或 MCP Bearer 头），并给出 Cursor/Claude Code/Codex 三种 MCP 配置写法——Muse 侧绝不索要/填写/落盘该 Key；模板中密钥一律 sync:false 不带值，是好习惯。
- 下载代码执行（高风险）：建议 Linux/macOS 用 `curl -fsSL https://raw.githubusercontent.com/render-oss/cli/main/bin/install.sh | sh` 装 CLI——管道直跑远程脚本，Muse 侧不照搬，装工具须走可审计来源并经用户确认。
- 外发/写操作：MCP 直创会真实创建服务/数据库并可写入 env 值（references 示例含把 JWT_SECRET/API_KEY 值经 MCP 传入）——密钥经对话/MCP 传输有泄露面，优先让用户在 Dashboard 自填 sync:false 项；git commit+push 改用户仓库，须确认。
- 危险参数：原技能建议网络受阻时提权重跑（sandbox_permissions=require_escalated）——Muse 侧按权限卡流程，不自行提权。
- 结论：流程与 Blueprint 规范可学；curl|sh 与经 MCP 传密钥两处禁用。

## Muse 适配映射
- 无 Render 连接器；用户站点在 Cloudflare（aivorka.com 等），部署走既有 Cloudflare 路线，本技能仅作流程参考（Blueprint/IaC 思路可类比 wrangler 配置管理）。
- 需用户账号，未启用：真部署前须用户明确指定项目与路线，并自行完成 Render 登录/API Key 设置（安全流程）；绝不索要/填写密钥。
- 可借用：代码库分析清单（框架/构建启动命令/env/数据存储/端口）、sync:false 密钥不入仓、validate→push→deeplink 顺序、部署后四项核查。

## 沙盒验收（2026-12-13）
- 配置生成 dry-run：/tmp 实例化 node-express 模板为 render.yaml，YAML 解析通过，type/runtime/build/start 字段齐全，sync:false 密钥项（API_KEY）确认无 value；assets/ 6 个模板全部 YAML 解析通过。
- 公开文档 render.com/docs/blueprint-spec 返回 200。未真部署、未登录、未装 CLI。
