# Sure — 可自托管的开源个人财务 App（Maybe 社区分支）

## 是什么

Sure（https://github.com/we-promise/sure ，we-promise 社区维护，AGPL-3.0，18k+ stars）是一个功能完整的**个人财务与财富管理 Web App**，可以完全自托管：账户聚合、交易流水、现金流、净资产曲线、消费分类、预算、投资持仓、贷款、账单、数据导入导出与备份，再加一个可选的 AI 助手。它是 **Maybe Finance 的社区分支**——Maybe 团队 2021–2022 年花了近百万美元做出这款 App，商业化失败后开源，原仓库已归档停更，Sure 是社区接棒维护的活跃分支（月度稳定版 + 高频 alpha 版，Ruby on Rails + PostgreSQL + Redis，Web 服务 Puma、后台任务 Sidekiq）。

访问形态：浏览器 Web、macOS 桌面端、移动 App、API 客户端，甚至 LLM Agent 都能接。它和同类商业产品（Mint、Monarch 等）最大的区别是：**数据跑在你自己的服务器上**，没有订阅费，没有第三方看你的账单。

## 什么时候用

- 想要一个「全家财务总览」（银行账户、信用卡、贷款、投资、加密、房产车辆都建模，各自带余额历史），但拒绝把交易数据交给商业公司时。
- 表格记账已经不够用，想要预算、现金流分析和净资产跟踪，又愿意自己维护一个 Docker 服务时。
- 想让 AI 助手基于**自己的**财务数据答问（「我上个月外卖花了多少」）且数据不出自家服务器时（AI 是可选项，可接云端模型或本地 Ollama）。

何时不用：没有一台能常开的机器/服务器，也不愿意用一键托管（Render、PikaPods 等）时；以及银行账户自动同步——它靠约 30 个第三方连接器（美国常用 Plaid 等），每个连接器要你自己去申请凭据，覆盖哪些银行因地区而异，国内银行基本别指望自动同步，主要靠导入。

## 怎么接入

只存技能说明，不用现在装。**自托管走 Docker Compose（官方推荐路径）**：

```
mkdir -p ~/docker-apps/sure && cd ~/docker-apps/sure
curl -o compose.yml https://raw.githubusercontent.com/we-promise/sure/main/compose.example.yml
curl -o .env https://raw.githubusercontent.com/we-promise/sure/main/.env.example
openssl rand -hex 64        # 生成的值填进 .env 的 SECRET_KEY_BASE
                            # 再设一个强 POSTGRES_PASSWORD
docker compose up -d
```

打开 http://localhost:3000 注册第一个账号。镜像 `ghcr.io/we-promise/sure`：用 `stable`（稳定版），`latest` 是 alpha。家里人注册完后，去 Settings → Self-Hosting 把注册开关关成 Closed，别让公开地址继续收新注册。

不想碰服务器：仓库提供 Render 一键部署（有含 AI / 无 AI 等几种模板）、PikaPods、Hostim 等一键托管。

本地开发（要改代码才需要）：按 `.ruby-version` 装 Ruby + PostgreSQL + Redis，`cp .env.local.example .env.local` → `bin/setup` → `bin/dev`；`rake demo_data:default` 可灌演示数据先看界面（演示账号见仓库 README）。

## 核心用法

- **先建账户模型再记账**：存款、信用卡、贷款、投资、加密、房产、车辆分别建账，各自维护余额历史，净资产曲线才准。
- **数据进来**：能接的连接器接上自动同步，接不上的用 CSV 导入；导入是长任务，走后台 worker 不阻塞页面。
- **日常看三件**：现金流（钱去哪了）、预算（各类目超没超）、净资产（总盘子的变化）。
- **AI 助手是独立的一层**：核心记账功能不开 AI 也完整可用；要开时分清两种形态——Simple AI（自备 OpenAI key）与 External AI（接外部网关）。本地跑聊天模型要有可靠工具调用能力，官方文档推荐的量级不低（本地约 qwen3-30b / gpt-oss-20b 起步），小模型别硬上。

## 注意事项

- **`SECRET_KEY_BASE` 是命门**：没单独设 `ACTIVE_RECORD_ENCRYPTION_*` 时，加密密钥由它派生，保护着银行 token、第三方 API key、MFA 密钥和邮箱。生成后**永不更换**——换了等于所有已加密数据读不出来、所有登录失效。它和数据库备份要一起当核心资产保管。
- AGPL-3.0：自己 fork 没问题，但要保留许可证、注明基于 Maybe Finance 且与 Maybe Finance Inc. 无关，也不能用 Maybe 的名字和 Logo（商标是人家的）。
- 财务数据是最敏感的数据之一：自托管的安全（访问控制、备份、更新）全在自己手里，别把实例裸奔在公网上不设防。
- 与 claude-trading-skills 的分工：那个管「交易流程与纪律」，Sure 管「记账与总览」，是两回事。

## 相关链接

- 仓库：https://github.com/we-promise/sure
- 自托管文档：仓库 docs/hosting/docker.md
