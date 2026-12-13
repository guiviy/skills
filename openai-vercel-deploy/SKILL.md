# OpenAI Vercel Deploy — Muse 适配版（只学流程，未启用）

## 来源与现状
- 原址：https://github.com/openai/skills/tree/main/skills/.curated/vercel-deploy （2026-12-13 核查仍存在）
- openai/skills 已 deprecated，现行示例在 https://github.com/openai/plugins （另有 plugins/vercel 多技能包）；本技能仍留在原 curated 目录。
- 许可证：MIT（Copyright Vercel，技能目录内 LICENSE.txt）。

## 学了什么（原技能要点，自述提炼）
- 流程：先查 Vercel CLI 是否安装；有则 `vercel deploy [path] -y`（默认 preview，--prod 仅用户明说）；无 CLI 或无凭证时走 fallback 脚本，返回 previewUrl + claimUrl 让用户认领。
- scripts/deploy.sh（301 行）：按 package.json 依赖 grep 识别约 40 种框架（顺序敏感，Next/Gatsby/Remix…Vite/Parcel 兜底）；目录打包为 tarball（排除 node_modules/.git/.env/.env.*），单 HTML 非 index.html 时改名；POST 到 claimable 部署端点 codex-deploy-skills.vercel.sh/api/deploy；轮询 previewUrl 至非 5xx（最长约 5 分钟）；输出 JSON。
- 部署超时建议 10 分钟；原技能说不要 curl 验证部署 URL、直接给链接（Muse 侧不照搬，交付前应验证）。

## 安全排查
- 密钥：脚本本身不读任何 Token/环境变量；CLI 路径依赖用户本机 Vercel 登录凭证。
- 外发（高风险）：fallback 把整个项目 tarball 上传到第三方端点 codex-deploy-skills.vercel.sh 并公开部署——只排除 .env*，其它密钥文件（如 config 里的 token、.npmrc、证书）会一并上传且站点公开可访问。未经用户明确同意、未审查打包内容，绝不运行。
- 命令/下载：无下载代码执行；tar 打包/解包在 mktemp 临时目录，trap 清理；输入 .tgz 时直接上传该文件。
- 写文件：仅临时目录 staging，不改源项目（改名发生在 staging 副本）。
- 危险参数：--prod 生产部署；原技能建议网络受阻时提权重跑（sandbox_permissions=require_escalated）——Muse 侧按权限卡流程，不自行提权。
- 结论：流程可学，fallback 上传路径风险高，默认禁用。

## Muse 适配映射
- 无 Vercel 连接器；用户站点在 Cloudflare（aivorka.com 等），部署走既有 Cloudflare 路线，本技能仅作流程参考。
- 需用户账号，未启用：真部署前须用户明确指定项目、preview/prod，并自行完成 Vercel 登录（安全流程）；绝不索要/填写 Token。
- 可借用：框架识别清单、preview 优先、部署后给链接、打包前排除密钥文件的检查习惯（且应比原脚本更严）。

## 沙盒验收（2026-12-13）
- bash -n 语法通过。未真部署、未登录、未运行 deploy.sh。
- 配置生成 dry-run：/tmp 生成示例 vercel.json 并 json 校验通过。
- 注意：本机 /opt/hatch/bin/vercel 并非 Vercel CLI（--version 不识别），不可误用。
