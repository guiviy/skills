# Context Mode 插件

一句话：免费本地插件（支持 11 个 coding agent），把工具输出挡在 agent 上下文窗口之外，完整输出留在本机 SQLite 索引里，agent 只拿它要的那部分。

官方仓库：https://github.com/mksglu/context-mode
文档：https://contextmode.ai/docs/engine/install
许可：Elastic License 2.0（ELv2，source-available）；插件免费、可在家与工作中用，
但不得拿它对外提供托管/管理服务等（详见 README License 节）。
注意区分：Context Mode Gateway 是另一个独立的托管订阅服务（账号+订阅、请求经其服务器），与本免费本地插件不是一回事；不要混淆，更不要擅自开通。

## 什么时候用

- coding agent 长会话里工具输出（读大文件、跑测试、lint、docker logs、git log、WebFetch、API 大 JSON）把上下文塞满、触发 compaction 后丢状态。
- 想省 token/费用又不想把数据发到第三方：插件零 telemetry、数据只在本机 `~/.context-mode`（每项目一个 `context.db`），装好后可离线工作。
- 适用 agent（README）：Claude Code、Codex、Gemini CLI、Qwen Code、Pi、OMP、OpenCode、Copilot CLI、Kiro、VS Code (Copilot)、ZCode。

## 原理要点

- hooks 拦截大输出：`PreToolUse` 检查 deny list、WebFetch、curl/wget、内联 HTTP/构建命令、超过 `OUTPUT_CAP`（16,384 B）的整文件 Read 与 `cat`/`tail` 类单文件倾倒；带行范围的 Read 照常执行。命中时 hook 停下调用并给出确切的 `ctx_*` 替代调用。
- Code Mode：agent 写一小段脚本在本地 sandbox 里读数据，只有脚本打印的内容进上下文。
- 完整输出分块（≤4,096 B）进 SQLite FTS5 双表索引（Porter 词干表 + trigram 表），`ctx_search` 用 BM25 + Reciprocal Rank Fusion 检索，snippet ≤800 B。
- compaction 时留 ≤2,048 B 状态快照，之后 `ctx_resume` 读回、`ctx_search` 按关键词找旧输出。
- README 基准（2026-11-01，≥10 KB 原始输出的 36 行，中位数）：99.4% 输出字节不进上下文；数字是项目自测，引用时注明来源与口径，不要当普遍保证。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

前置：Node 24.15.0 或更高；Windows 另需 Git for Windows（shell 工具跑在 Git Bash）。
npm 包与命令名都是 `context-mode`。通用路线（适用于每个 agent）：
```sh
npm i -g context-mode
context-mode setup
```
各 agent 也有原生命令，例如：
```sh
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
codex plugin marketplace add mksglu/context-mode
codex plugin add context-mode@context-mode   # 之后还需 npm i -g context-mode 与 context-mode setup --agents codex 信任 hooks
gemini extensions install https://github.com/mksglu/context-mode
pi install npm:context-mode
opencode plugin add context-mode
```
Copilot CLI / Kiro / VS Code 走 `npm i -g context-mode` + `context-mode setup --agents <name>`。
`setup` 同时是修复工具：先展示计划、保存旧配置再应用，中途失败会恢复。
卸载：`context-mode setup --remove` 后 `npm rm -g context-mode`（各 agent 另有原生 remove 命令）。
装完重启 agent，跑 `/ctx-doctor` 自检（每项打印 PASS 或修复命令）。

## 核心工具（MCP `ctx_*`）

| 工具 | 作用 |
|---|---|
| `ctx_execute` | 在 sandbox 跑代码/shell 命令，只返回打印内容 |
| `ctx_batch` | 一次跑多条命令、索引输出并搜索 |
| `ctx_index` | 把文件/文本/URL 索引进项目数据库 |
| `ctx_search` | 搜本地索引，只返回匹配片段 |
| `ctx_resume` | 返回本地状态块（≤2,048 B）或按 `seq` 取整行 |
| `ctx_stats` | 显示多少输出被挡在上下文外（agent 内 `/ctx-stats` 等） |
| `ctx_doctor` | 检查安装（`/ctx-doctor`，报 bug 时附完整报告） |
| `ctx_upgrade` | 安装/升级/卸载（`/ctx-upgrade` 后自动跑 doctor） |
| `ctx_purge` | 按 session/source/project 删除索引数据（不可撤销） |

典型用法：大 JSON/日志不要整读，让 agent 用 `ctx_execute` 写脚本算出答案只打印结果；
大网页先 `ctx_index` 再 `ctx_search`；批量命令用 `ctx_batch` + queries。

## 注意事项/限制

- "sandbox" 只指输出不进上下文：`ctx_execute` 代码以你的用户身份在本机运行，
  有你的文件、网络与环境（除 preload 变量如 `NODE_OPTIONS` 被剔除）；
  务必保留 agent 自身的权限确认，deny/ask 规则对 `ctx_execute`/`ctx_batch` 同样适用，
  但运行时拼接/解码出的命令不在文本匹配范围内。
- 网络调用仅四类且都由用户/agent 发起：`ctx_index` 抓 URL（拦截私网/链路本地地址）、
  doctor 查 npm dist-tags、upgrade 时 `npm i -g`、安装/更新本身。索引数据用 `ctx_purge` 删除。
- hook 出错时以 exit 0 放行并写 `~/.context-mode/hook-errors.log`，不会卡死 agent；
  排查问题先看该日志与 `/ctx-doctor`。
- Gateway（Recall/Memory/跨会话跨 agent 记忆、成本报表）是付费托管服务，请求经其服务器；
  单项目单机用插件即可，需要 Gateway 时须用户明确决定，不要默认开通或填账号。
- 安装会改各 agent 的配置目录并加 hooks/MCP/skills，执行前须用户确认；本技能只记录，不执行。
