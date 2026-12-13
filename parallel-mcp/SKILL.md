# Parallel MCP — 免 Key 联网搜索与批量读页

来源：Parallel 官方文档 docs.parallel.ai/integrations/mcp/quickstart 与 parallel.ai/mcp（2026-12-13 核实）。端点 `https://mcp.parallel.ai/mcp`（Streamable HTTP）。本技能只记录用法，未实际接入、未向该端点发送任何用户信息；接入须用户明确点头后另行走连接器流程。

## 是什么

- Parallel 托管的远程 MCP 服务器，给任何 MCP 客户端加联网能力：搜索、读页、带引用的判断、深度研究、图片搜索。
- 免注册免 Key 就能用一部分：`web_search`、`web_fetch`、`web_decisions`、`image_search`（仅 fast 模式）免费、限速较低。
- `web_research`（深度研究出带引用报告）必须登录（OAuth，连 `https://mcp.parallel.ai/mcp?login`）或带 API Key；image_search 的 advanced 模式和更高限速同样要认证。

## 工具一览

| 工具 | 干什么 | 免费 |
| --- | --- | --- |
| `web_search` | 搜网页，返回排序后的相关摘录；默认 fast 模式 | 是 |
| `web_fetch` | 一次读最多 20 个 URL，返回聚焦摘录或全文 Markdown，含 JS 重页面和 PDF | 是 |
| `web_decisions` | 对一个对象回答类型化问题（是/否概率、多选一、按量表打分），带引用 | 是 |
| `image_search` | 搜图片，返回直链和所在页面 | 仅 fast |
| `web_research` | 单问题深度研究，同一次调用返回带引用答案 | 否，需登录/Key |

## 配置要点（提炼自官方文档，未执行）

- 通用 MCP 客户端配置就是一个远程 server 条目，URL 填 `https://mcp.parallel.ai/mcp`，无 Key。
- 只想暴露部分工具：URL 加 `?tools=web_search,web_fetch`（逗号分隔，列表即全集，漏写的工具不出现）。
- 固定每次调用参数：请求头 `x-parallel-mcp-config` 传 JSON，按工具名分 `override`（模型改不了）和 `model_choice`（模型可逐次选的字段）；可锁搜索模式、结果数、包含/排除域名、web_fetch 是否全文。
- 搜索模式：fast 为默认；turbo 延迟最低但只支持英文和日文查询。中文查询用 fast。
- 旧端点 `search.parallel.ai/mcp` 已被新端点取代，不再更新，新接入一律用新 URL。

## 何时用 / 怎么用好

- 需要一次读很多页做对比核查时，web_fetch 批量 20 URL 比逐页抓省轮次；先 web_search 缩小候选，再 fetch 深读。
- web_search 的 objective 写清一个目标，search_queries 给 2–3 条 3–6 词的多样化关键词；site: 只写裸域名，不带路径。
- 只要摘录够答就别开全文，省上下文；要逐字核对（价格、条款、数字）才开 full content。
- web_decisions 适合“这几家哪家还在招人/这个说法概率多高”这类要证据支撑的判断题，答案必须连引用一起看。

## 限制与注意事项

- 查询内容会发到 Parallel 服务器：不要把用户私人信息、账号、内部文件内容放进查询或 URL。
- 免费档限速低，批量任务会撞墙；撞限速就降频或回退内置搜索，不要注册账号绕。
- 摘录是压缩过的，可能丢上下文；关键数字回原页核对，引用链接保留出处。
- 与现有工具关系：Muse 内置 browser.search / browser.open 已覆盖日常查证，这个技能的增量在“给其他 MCP 客户端（如用户自己的编码工具）加联网”和“一次 20 页批量读”。日常任务优先内置工具，不必为它多接一层。
