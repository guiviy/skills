# Firecrawl — 把网站变成 LLM 可用的干净数据

## 是什么

Firecrawl（https://github.com/firecrawl/firecrawl ，核心 AGPL-3.0、SDK 为 MIT）是一个 API 优先的网页数据服务：给它 URL，返回干净的 Markdown、结构化 JSON、HTML 或截图——专为喂给 LLM / RAG / Agent 而生。它替你处理 JavaScript 渲染（无头 Chromium）、代理与反爬、PDF / DOCX 解析，输出比原始 HTML 省约三分之二的 token。

三种形态：

- **Firecrawl Cloud**：官方托管（firecrawl.dev），按量计费，功能最全（搜索、结构化抽取、Interact、Agent、550+ 数据源的 Alexandria）。
- **Firecrawl Local**：单个本地二进制，在自己机器上跑 scrape / crawl / map，并能以 MCP 服务器形式接进 Claude Code、Cursor、Codex 等 Agent；本地干不了的（搜索、结构化抽取）才回落到云端。
- **自托管服务器**：从源码用 Docker Compose 部署完整栈（API + Playwright + Postgres 队列 + Redis + RabbitMQ），自带 API 与云端兼容。

v2 API 的主要端点：`scrape`（单页）、`crawl`（整站）、`map`（只列全站 URL）、`search`（搜索并抓取）、`batch scrape`（批量）、`interact`（在抓到的页面上点击输入）、`agent`（只给需求描述、不用给 URL，它自己找并抽取，取代旧的 `/extract`）。

## 什么时候用

- 要把某个网站/文档站整站抓成 Markdown 喂给模型或建知识库时（crawl + scrape 是主力场景）。
- 要从网页里抽结构化数据（价格、列表、联系方式）成 JSON 时（云端结构化抽取，或自托管接自己的模型）。
- 给 Agent 配一个「能上网读页面」的工具时（MCP 接入，或 Local 的 `init` 一键注册到本机各 Agent）。
- 抓取量大、云端按页计费不划算时，自托管或 Local 顶上。

不适合：只偶尔读一两个公开页面——那用浏览器工具直接读更轻；以及任何绕过付费墙、违反目标站点条款的抓取（见注意事项）。

与已有 scrapling 技能的区别：Scrapling 是本地 Python 抓取库，自己写爬虫代码、自己管解析；Firecrawl 是服务化的「URL 进、干净数据出」，带渲染、队列和结构化抽取，适合不想维护爬虫代码的场合。两者可按活选用。

## 怎么安装

只存技能文件，不用现在装。

**1. 云端（最快）**

注册 firecrawl.dev 拿 API key（`fc-` 开头），然后：

```
npm install firecrawl            # Node
pip install firecrawl-py         # Python
export FIRECRAWL_API_KEY=<你的 key>
```

免 key 也能低额度试 scrape / search（按 IP 限量）；crawl、map、batch 必须有 key。命令行：`npm install -g firecrawl` 后 `firecrawl login`，再 `firecrawl scrape <URL>`。

**2. Local（本地二进制）**

```
cargo install firecrawl-local
firecrawl-local scrape https://example.com --markdown
firecrawl-local crawl https://docs.example.com --limit 50 --out ./pages
firecrawl-local serve            # 在 localhost:3002 提供 v2 API，本地路由免 key
firecrawl-local init             # 把它注册为本机各 Agent 的 MCP 服务器
```

没装 Rust 工具链时可用 `npx -y firecrawl-cli@latest scrape <URL>` 走云端同款抓取。

**3. 自托管**

```
git clone https://github.com/firecrawl/firecrawl.git && cd firecrawl
git checkout <最新发布标签>
docker compose up -d             # API 在 http://localhost:3002
```

SDK 里把 `apiUrl` 指向自己的实例即可，代码不用改。

## 核心用法

- **单页抓取**：`app.scrape(url, formats=["markdown"])` 取 `.markdown`；要结构化就给 JSON schema / 提示词走抽取格式。
- **整站抓取**：crawl 是异步任务，设好 `--limit` 和路径过滤再跑，先用 map 看全站 URL 清单估量规模，别一上来全站无上限。
- **搜索**：search 端点直接返回带正文的结果，适合「先搜后读」的研究型任务。
- **Agent 端点**：只描述要什么数据（如「这家公司官网上的定价表」），它自己定位页面并抽取——省去手写爬取逻辑，但结果要抽查。
- **接 Agent**：Local 的 `init` 或云端 MCP 服务器，把 scrape/crawl/map 变成 Agent 的工具。

## 注意事项

- **自托管默认无鉴权**（`USE_DB_AUTHENTICATION=false`）：只绑本机/内网还行，**绝不能裸奔暴露到公网**——谁都能白用你的机器抓站；要暴露必须前面加带 key 的反向代理，并给抽取功能配好自己的模型 key（OPENAI_API_KEY 或兼容端点 / Ollama）。
- 云端按抓取量计费，整站 crawl 前先用 map 估页数、设 limit，别让失控的爬取烧掉额度。
- 抓取要守规矩：遵守 robots.txt 与站点条款、不抓付费墙后内容、不拿去做侵权复制；Firecrawl 只是工具，合规责任在使用方。
- 许可证：核心 AGPL-3.0——自托管自用没问题，拿它改造成对外服务要先看清 AGPL 的开源义务；SDK 是 MIT。

## 相关链接

- 仓库：https://github.com/firecrawl/firecrawl
- 文档：https://docs.firecrawl.dev
- 云端：https://firecrawl.dev
