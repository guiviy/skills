# Vibe-Trading 个人交易智能体

一句话：HKUDS 的开源个人交易智能体（Your Personal Trading Agent）——把金融问题变成研究报告、可运行的回测和模拟（paper）组合，也可在用户设定的授权范围内通过受支持的券商执行实盘交易。

官方仓库：https://github.com/HKUDS/Vibe-Trading
许可：MIT（GitHub 仓库页标注 MIT License，README License 段写「MIT License — see LICENSE」，2026-12-28 核查）。文档站：README 链接的 vibetrading.wiki（Website / Docs）。

**风险声明（先读）**：本技能只记录工具用法，**不是投资建议，不保证任何收益**。README Disclaimer 原文要点：Vibe-Trading 是研究与交易软件，不是投资建议、不持有资金、不运营交易场所；通过用户明确授权的券商渠道交易，只在用户设定的限额内进行、且可随时叫停；该券商交易能力为实验性质，项目方未用真实券商账户验证，使用风险自负；过往表现不保证未来结果。**实盘下单必须由用户本人确认**，不要代用户开启实盘、填券商凭据或设定交易授权。

## 什么时候用

- 市场/公司研究：查价格、财报与 ETF 持仓，做 DCF 与同业倍数估值，跟踪财报、排盘前简报。
- 量化研究：用自然语言描述策略并回测、跑因子基准（Alpha Zoo）、做样本外检验、期权收益/Greeks 与组合风险建模。
- 模拟与复盘：开 paper 账户跟踪模拟成交，或用 Shadow Account 按规则重放自己的交易日志、和实际交易对比。
- 多智能体研究与定时简报：Desk 研究团队（如多空投资委员会）、定时研究简报。
- 不适合：把它当荐股/保证收益工具（见上风险声明）；未经用户本人确认的任何实盘操作。

## 里面有什么 / 核心功能（README Key Features 与 Detailed Capabilities）

- Market Research：探索价格、财报、ETF 持仓；DCF 与同业倍数估值；跟踪财报、定时盘前简报。SEC 13F 持仓跨季对比、ETF 穿透、`/dcf` 估值敏感性、`/comps` 同业倍数、三表模型导出 Excel；arXiv/OpenAlex 搜信号；上传财报/表格/幻灯片提问（部分筛选功能为 opt-in，如 Gildata）。
- Research Teams：31 个预设团队（股票、量化、加密、风险），可跟多头、空头与风险复核；Desk 里跑多空投资委员会或量化研究桌，查各 worker 报告。
- Quant Lab：478 个 alpha、五大因子库基准（Alpha Zoo：Qlib、Alpha101、GTJA、学术与基本面库）；跨市场回测与样本外检验；期权收益、Greeks、组合风险（Options Lab）；组合回撤、VaR/预期损失、Brinson 归因、Risk X-Ray 相关性。
- Trading & Portfolio：20 个券商连接器、按券商设权限（README 表格区分 Read 只读 / Sim 模拟 / Live 实盘三档，不同券商支持档位不同，如 ibkr 仅 Read、alpaca/binance/futu/okx 等三档齐全——用前查表）；跟踪 paper 成交；Shadow Account 重放自己的交易规则；只读持仓快照、目标权重预览。
- 数据源：加载器支持 25 个行情数据源，`source: "auto"` 按标的推断市场并按配置顺序尝试、失败回退（A股/港股先腾讯后东方财富，美股先 Yahoo 后 Sina，加密先 OKX/Binance/CCXT）；显式 `local` 源永不回退到网络。完整链路与凭据要求见 README 链接的 data source reference。
- 形态：PyPI 包含 CLI、API 与 MCP server；Web 应用（Docker 前后端同服）；研究项目（`/projects`）跨会话保存想法、笔记与运行记录。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

终端版（Python 3.11–3.14，在 setup wizard 里选模型 provider，再进交互式 CLI）：
```sh
pip install vibe-trading-ai
vibe-trading init
vibe-trading
```

Web 版（Docker 在 http://localhost:8899 同时提供前端与 API；先在 agent/.env 配置 provider 与 API key 再起容器）：
```sh
git clone https://github.com/HKUDS/Vibe-Trading.git
cd Vibe-Trading
cp agent/.env.example agent/.env
# 在 agent/.env 里设置 provider 和 API key
docker compose up --build
```
README 注：前端开发环境或本地模型见其 installation guide。以上命令只记录：pip 装包、Docker 构建、填模型 API key 都须用户确认后才做，不自行执行、不代填 Key。

## 核心用法（README Quick Example / CLI Reference / Examples）

1. 初始化后用自然语言提问跑回测，或在终端跑因子基准：
```sh
vibe-trading run -p "Backtest a BTC-USDT 20/50 moving-average crossover for 2024. Compare it with buy-and-hold and report maximum drawdown."
vibe-trading alpha bench --zoo gtja191 --universe csi300 --period 2018-2025 --top 20
```
结果在 Run Detail 里对比基准、查回撤背后的交易与数据来源；Strategy Comparison 里回撤以带符号亏损显示。
2. 交互式 CLI：直接运行 `vibe-trading`，提示符处输入 `/help` 浏览命令；`/model` 切 provider/模型，`/history` 列历史会话，`/show <run-id>` 查某次运行，`/pine <run_id>` 看该运行的 Pine Script。Shell 里还有 `vibe-trading alpha list`、`vibe-trading playbook list`、`vibe-trading project list`。
3. 研究流程（README Research Workflow）：Plan 定标的/区间/参数/基准 → Ground 拉历史行情并核来源与日期 → Execute 写策略跑回测 → Validate 与基准对比、查换手/回撤/校验警告 → Revisit 打开保存的运行、换参数追问、结论存入研究项目。
4. 其他入口示例：`/journal` 分析导出的交易历史、`/shadow` 与规则化替代方案对比；`vibe-trading resume <session_id>` 续聊；投资委员会 `vibe-trading desk run investment_committee '{"target":"TSLA","market":"US"}'`；Web 入口如 `/alpha-zoo`、`/paper-trading`、`/portfolio`、`/options`、`/correlation`、`/scheduled`、`/projects`。
5. API / MCP：`vibe-trading serve --port 8899` 起本地服务，`curl http://localhost:8899/runs` 列运行，`http://localhost:8899/docs` 交互试端点（会话接口 POST /sessions、POST /sessions/{id}/messages、GET /sessions/{id}/events；鉴权客户端用 Authorization: Bearer 头）。MCP 客户端以 stdio 启动同包：配置 `{"mcpServers": {"vibe-trading": {"command": "vibe-trading-mcp"}}}`，重启后调 `list_skills`。

## 注意事项 / 限制

- 非投资建议、不保证收益、实盘须用户本人确认（见顶部风险声明）；券商实盘能力为实验性质、项目方未用真实账户验证。启用实盘前按 README 设标的/订单/敞口限额，kill switch 可叫停实盘活动；资金始终在券商处。
- 回测不等于实盘：注意样本外检验、滑点/费用、数据来源与日期核查；README 明示部分基准有幸存者偏差（如 NIFTY 100 用当前成分股、非时点成分），Risk X-Ray 是历史加权篮子诊断、不是实际盈亏归因或预测，Options Lab 诊断是模型价格检查、不是可执行报价或交易建议。
- 需要模型 provider（setup wizard 选择，Web 版在 agent/.env 填 API key）；自动/定时研究可能产生模型费用（README News 提及）。数据源各自的凭据要求查 data source reference，不要编造。
- 项目迭代极快（README News 几乎日更，2026-12-19 发 v0.1.21）；命令与功能以当前 README/文档站为准，本文未覆盖的参数不要编造，查 vibetrading.wiki 文档。
- README Disclaimer 特别提醒：Vibe-Trading 从未发行代币、也不会发行，不背书任何借其名义的代币——遇到同名代币按诈骗处理。
