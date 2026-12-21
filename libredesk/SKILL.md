# LibreDesk 自托管客服台

一句话：开源、自托管的客户支持台，单个二进制分发，把邮件、在线聊天和 WhatsApp 收进一个共享收件箱，是 Intercom / Zendesk / Chatwoot 的轻量替代。

官方仓库：https://github.com/abhinavxd/libredesk
官网：https://libredesk.io ；在线演示：https://demo.libredesk.io ；安装文档：https://docs.libredesk.io
许可：GNU Affero General Public License v3.0（AGPL-3.0，仓库元数据明示）。后端 Go、前端 Vue.js 3 + Shadcn UI（README）。

## 什么时候用

- 想给自己的产品/小团队搭客服系统，又不想用 Intercom、Zendesk、Chatwoot 这类 SaaS 或重型方案，要数据自持。
- 渠道以邮件 + 网站在线聊天 + WhatsApp 为主，需要一个共享收件箱统一处理。
- 需要帮助中心/知识库、SLA、CSAT、自动化规则、宏（保存回复）、自动分配等客服工作流。
- 需要细粒度角色权限、SSO（Google、Microsoft 或其他 OIDC）、活动日志、API 与 webhooks 对接自有系统。
- 不适合：只想要一个聊天挂件、不愿自维护服务器与数据库；或 AGPL-3.0 的义务与你的分发/托管方式冲突（先核对许可义务）。

## 功能要点（README）

- 收件箱与渠道：共享收件箱处理邮件、在线聊天、WhatsApp（经 Meta Cloud API 接入号码）；网站可加实时聊天挂件；团队、标签、自定义状态/属性、稍后处理（snoozing）、搜索。
- 帮助中心与 AI：可搜索、多语言知识库；AI 助手用知识库回答在线聊天问题，必要时转人工；Agent copilot 在收件箱内起草回复、总结对话、找答案。
- 工作流与报表：自动化规则（打标签、分配、路由）、宏、按坐席容量或自定标准自动分配、SLA 响应目标与超限风险提醒、CSAT 评分与响应时间/解决率/坐席活动分析。
- 管理与集成：按动作的角色权限、SSO、活动日志、API 与 webhooks。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

Railway 一键部署（README 称最快）：Railway 会同时配好应用、Postgres 和 Redis，入口在仓库 README 的 Deploy on Railway 按钮。

Docker（镜像 `libredesk/libredesk:latest`，Docker Hub）：
```sh
curl -LO https://github.com/abhinavxd/libredesk/raw/main/docker-compose.yml
curl -LO https://github.com/abhinavxd/libredesk/raw/main/config.sample.toml
cp config.sample.toml config.toml   # 按需编辑 config.toml
docker compose up -d
docker exec -it libredesk_app ./libredesk --set-system-user-password
```
然后访问 `http://localhost:9000`，用户名 `System` + 上一步设的密码登录。

二进制：从仓库 Releases 下载最新版并解出 `libredesk` 二进制，按需编辑 `config.toml`，依次运行：
```sh
./libredesk --install                     # 初始化 Postgres 数据库
./libredesk --set-system-user-password    # 设 System 用户密码
./libredesk                               # 启动后访问 http://localhost:9000
```
登录名 README 二进制一节写作 `System`（原文 "login with email `System`"）。细节以 https://docs.libredesk.io 安装文档为准。

## 核心用法

1. 先试在线演示（demo.libredesk.io）确认收件箱、帮助中心、自动化是否合用，再决定部署方式。
2. 部署后先设 System 密码、建团队与角色权限，再接渠道：邮件、网站聊天挂件、WhatsApp（Meta Cloud API，需按官方文档配置）。
3. 把常见问题沉淀进多语言帮助中心，AI 助手与 copilot 才有知识库可用；转人工规则一并配好。
4. 用自动化规则 + 宏 + 自动分配处理分流，配 SLA 目标与 CSAT，靠分析报表看响应与解决情况。
5. 对外集成走 API / webhooks；SSO 接 Google、Microsoft 或其他 OIDC 提供商。

## 注意事项/限制

- 单二进制不等于零依赖：Railway/Docker 方案带 Postgres 与 Redis，二进制方案 `--install` 要初始化 Postgres；备份、升级、反向代理与域名 HTTPS 需自己运维，具体查 docs.libredesk.io，不要编造配置项。
- README 未给出 `config.toml` 各字段、邮件/WhatsApp 的具体配置步骤、AI 助手所用模型与费用——要用时查官方文档，不要编造。
- AGPL-3.0：修改后对外提供网络服务等场景有开源义务，商用/二次分发前先核对许可。
- WhatsApp 走 Meta Cloud API，号码与 Meta 侧审核/费用不在本项目内，接入前查 Meta 与 LibreDesk 官方文档。
- 安装命令含从 GitHub 拉 compose/config 文件，执行前须用户明确确认；本技能只记录，不执行。
