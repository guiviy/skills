# OpenAI Build Web Apps — Muse 适配版

## 来源与现状
- 原址：https://github.com/openai/plugins/tree/main/plugins/build-web-apps （2026-12-13 克隆核查存在，公开页可达；plugins 仓 HEAD 2026-12-10）
- 结构与 skills 仓不同：这是插件包——`.codex-plugin/plugin.json`（name build-web-apps、version 0.1.2、license MIT、skills 指向 ./skills/）+ agents/openai.yaml + assets + skills/ 下 6 个子技能。无任何脚本（138 个文件全是 Markdown/JSON/图片），执行全靠宿主 Agent 的浏览器/生图/终端工具。子技能 react/supabase/shadcn/stripe 源自 Vercel/Supabase/shadcn/Stripe 官方最佳实践的再打包。

## 学了什么（六子技能分节）
### 1. frontend-app-builder（185 行 + imagegen 参考 132 行）
- 先设计后编码：先用生图出完整视觉概念（多区块站逐区块一张可读概念图，不靠一张长图裁切；仪表盘/游戏出主屏+状态/响应式图），用户接受后概念即生产规格，实施不许擅自 reinterpret；完成标准是与概念 10/10 忠实、agency sign-off。
- 硬规则：概念前把用户具体需求（目的/受众/区块/文案/数据/响应式）写进 brief，不许生图编造指标与主张；编码前从概念抽设计系统（tokens/字体/组件族/间距/图标/容器模型、首屏允许文案清单、颜色锁——白底不许漂成奶油色、hero 图无遮罩不许加 tint）；新复杂应用默认 React+Vite、组件拆分不写巨型 App；真实 UI 文案控件必须代码原生，不许拿截图当 UI；游戏资产（精灵/瓦片/视差层）生图做、HUD 与物理代码做。
- 反 AI 味默认：hero 眉标/kicker/pill 默认禁止；低-中密度、留白、容器克制（不默认卡片网格/嵌套卡）；7/10 创意度。
- 验证：浏览器实测桌面+移动视口、概念图与截图并排 view_image 对照、至少五点保真台账（文案/布局/字体/配色/间距/响应式）、首屏文案 diff、图标与排版审计；功能 QA 不能替代保真 QA；交付前删临时 QA 产物。
### 2. frontend-testing-debugging（142 行）
- 渲染后前端的测试/调试闭环：先定一句话 target flow；浏览器路径分级（Browser 插件可用优先→不可用用 Playwright 并记录原因→调用失败属 blocker、未经允许不擅自降级）。
- 必查六项：页面身份（URL/标题）、非空白 DOM、无框架错误遮罩、控制台 error/warn、截图证据、至少一次目标交互的状态证明；视觉活加桌面+移动视口与 mismatch 台账；不擅自装浏览器依赖；截图/报告/临时脚本不写进仓库（除非用户要）。
- 交付用 QA 报告形：Summary/Environment/Changes Verified/Checks 表/Interaction Loop/Evidence/Commands/Remaining Risk，截图集中放文末。
### 3. react-best-practices（142 行 + 64 条规则文件）
- Vercel 的 React/Next 性能规则，8 类按影响排序：消瀑布（async-，并行/延迟 await/Suspense）、包体积（bundle-，直引避 barrel、动态导入、第三方延迟）、服务端（server-，auth/缓存/序列化瘦身/after()）、客户端取数（client-，SWR 去重、被动监听）、重渲染（rerender-，派生状态、memo、transition）、渲染（rendering-，content-visibility、hydration 无闪烁）、JS 微优化（js-，Map 索引/Set 查找）、高级模式（advanced-）。每条规则文件含错误/正确代码对照；AGENTS.md 为全量合辑。
### 4. shadcn-best-practices（240 行 + rules/、cli.md、customization.md、mcp.md）
- shadcn/ui 组件以源码形式经 CLI 装进项目。原则：先查现有/社区 registry 再写自定义、组合不重造、用内置 variant、语义色不用裸色值。
- 关键规则：className 只管布局、gap 不用 space-*、size-*、cn()、表单 FieldGroup+Field 与 data-invalid/aria-invalid、Group 内放 Item、Dialog/Sheet/Drawer 必有 Title、完整 Card 组合、图标 data-icon 且不加尺寸类；项目上下文（aliases/isRSC/tailwindVersion/style/base radix-vs-base/iconLibrary/resolvedPaths/framework/packageManager）以 `shadcn info --json` 为准不许猜；写组件前先 `shadcn docs` 拉文档 URL 核 API。
- 更新流程：--dry-run/--diff 逐文件智能合并，--overwrite 须用户明确批准；registry 必须用户指定不许默认猜；换 preset 先问 reinstall/merge/skip，--force --reinstall 会覆写全部组件。
### 5. stripe-best-practices（27 行 + 4 参考）
- 路由表：一次性支付→Checkout Sessions；内嵌表单→Checkout+Payment Element；存卡→Setup Intents；平台/市场→Connect Accounts v2；订阅→Billing+Checkout；内嵌金融账户→Treasury v2。写代码前读对应 reference（payments/connect/billing/treasury），API 版本钉 2026-02-25.clover（用时须复核现行版）。
### 6. supabase-best-practices（63 行 + 31 条参考）
- Supabase 的 Postgres 规则，8 类：查询性能（query-，索引/部分索引）、连接管理（conn-，池化/预备语句）、安全与 RLS（security-，RLS 基础/性能、权限）、schema（schema-，类型/主键/分区）、并发锁（lock-）、数据访问（data-，N+1/分页/upsert）、监控（monitor-，EXPLAIN/pg_stat）、高级特性（advanced-）。每条含反例/正例 SQL 与 Supabase 备注。

## 安全排查
- 密钥：插件本身无脚本、不读环境变量；但流程会触及密钥面——frontend-app-builder 要求 AI 功能走 openai-developers 的 API-key 凭证流（不许假 key/占位 env），stripe/supabase 实施必然涉及 secret key/数据库连接串。Muse 侧绝不索要/填写/落盘任何密钥，只用用户已连接的连接器或其自有环境，密钥不进聊天与文件。
- 下载代码/任意命令：shadcn 子技能核心动作是 `npx shadcn@latest`（@latest 不钉版、从 registry 拉组件源码写进项目，含社区 registry 第三方代码）——供应链风险面最大；且 SKILL.md 顶部有宿主注入式命令 `` !`npx shadcn@latest info --json` ``（加载技能即执行）。Muse 侧：不因加载技能自动执行命令；跑 npx 前确认项目与 registry 来源、优先 --dry-run/--diff 预览、装后逐文件读新增代码再用；--force/--reinstall/--overwrite 一律先经用户明确批准。
- 写文件范围：建站/装组件写用户项目目录；QA 产物按原技能放仓库外。生图概念与截图属本地产物，交付前清临时文件。
- 外发：浏览器测试访问本地 dev server 或用户给的 URL；stripe/supabase 真调用即真实支付/数据库操作，须用户账号与明确授权，默认只做代码与配置层、不实扣不实写生产库。
- 结论：纯文档插件无自带代码风险；风险在它指挥的动作——npx 拉第三方源码、覆写式 preset、支付/数据库实操，逐项设闸。

## Muse 适配映射
- 分工：Muse artifact/web 技能负责“做出来并交付”（网页/应用 artifact、文件构建）；本技能补“做之前先定概念规格、做完保真验收”的方法与 React/shadcn/Stripe/Supabase 四套规则速查。已有技能分工：ui-ux-pro-max 管设计系统生成（风格/配色/字体推理与 tokens 持久化），hallmark 管反 AI 味整页构建与 sloplint 终审，impeccable 管已有界面逐项评审，modern-web-guidance 管 Web 平台新特性，astryx/openui/stitch-skills 是组件/生成路线备选——同一页面只选一套主流程，本技能的 frontend-app-builder 与 hallmark 二选一做概念与终审，不叠跑。
- 生图概念：Muse 侧用媒体生成出概念图、artifact 实施、浏览器/截图对照验收；概念图数量按区块克制（不照搬 Codex 的逐区块大图量产），小改动跳过概念环节。
- Stripe：Muse 有 Stripe 连接器（商户侧客户/产品/订阅/退款管理），与本技能的“写集成代码”互补；真收款配置须用户账号操作，不代填密钥。Supabase 无连接器，只给 schema/RLS/SQL 层建议，执行在用户自有环境。

## 沙盒验收（2026-12-13）
- plugin.json 解析通过（build-web-apps 0.1.2、MIT）；6 子技能齐全；react 规则 64 条、supabase 参考 31 条计数核对；确认全插件零脚本文件。
- 最小样例构建：按 tokens+语义色+响应式断点写静态仪表盘样例（index.html+app.js，含真实点击计数交互、无 hero 眉标），node --check 通过，本地 HTTP 服务实取首页与脚本均 200 且标题/交互元素在场。未跑 npx shadcn（避免未钉版下载第三方代码，仅做文档级 dry-run 审查），未连 Stripe/Supabase 账号。
