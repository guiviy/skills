# OpenAI Netlify Deploy — Muse 适配版（只学流程，未启用）

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/netlify-deploy （2026-12-13 全量克隆核查仍存在）
- openai/skills 已 deprecated，现行示例在 https://github.com/openai/plugins ；plugins README 提及 plugins/netlify，但 2026-12-13 克隆的 plugins/ 目录内无 netlify（亦无 render），本技能未迁移，仍以原 curated 版为准。
- 许可证：Apache-2.0（技能目录内 LICENSE.txt）。

## 学了什么（自述提炼）
- 六步：`npx netlify status` 查登录与链接状态 → 未链接先按 Git remote 链接（`netlify link --git-remote-url`），失败再 `netlify init` 交互新建（选 team/站名/构建设置/生成 netlify.toml）→ 装依赖（按包管理器识别）→ 部署：默认 preview 草稿（`netlify deploy` 给唯一 URL），新站或明说才 `--prod` → 汇报 deploy URL/生产 URL/日志链接。
- netlify.toml 要点（references/ 3 篇：CLI 命令、部署模式、toml 指南）：build command+publish 目录、框架默认（Next.js→.next、Vite→dist、静态→当前目录）、从 package.json 推断框架；`netlify build --dry` 可干跑校验。
- 环境变量：不入 Git，在 Dashboard Site Settings 里设，构建时 process.env 读取。无 scripts/，纯指令。

## 安全排查
- 密钥：技能给出 NETLIFY_AUTH_TOKEN 环境变量备选并附生成链接——Muse 侧绝不索要/填写/落盘 Token；主路径是浏览器 OAuth（`netlify login`），由用户自理。
- 下载代码执行：全程 `npx netlify` 即时拉取并运行 npm 包（供应链面），且部署前跑 `npm install` 执行项目依赖脚本——启用时须用户确认项目来源，优先固定版本/已审查依赖。
- 外发/写操作：deploy 把构建产物上传 Netlify 并公开（preview URL 亦可访问）；init/link 改本地 .netlify 链接状态并可能生成 netlify.toml；--prod 直接上生产。
- 危险参数：--prod 生产部署；原技能建议网络受阻时提权重跑（sandbox_permissions=require_escalated）——Muse 侧按权限卡流程，不自行提权。
- 结论：流程可学；npx 即时执行+产物公开上传，启用须用户明确指定项目与 preview/prod。

## Muse 适配映射
- 无 Netlify 连接器；用户站点在 Cloudflare（aivorka.com 等），部署走既有 Cloudflare 路线，本技能仅作流程参考。
- 需用户账号，未启用：真部署前须用户明确指定项目、preview/prod，并自行完成 Netlify 登录（安全流程）；绝不索要/填写 Token。
- 可借用：status→link→init 探测顺序、preview 优先、框架默认构建/发布目录表、密钥只放平台环境变量。

## 沙盒验收（2026-12-13）
- 配置生成 dry-run：/tmp 生成示例 netlify.toml（build command/publish+SPA redirect），tomllib 解析通过。
- 公开文档 docs.netlify.com/cli/get-started 返回 301（可达）。未真部署、未登录、未运行 npx netlify。
