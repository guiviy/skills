# Claude Trading Skills — 个人投资者的交易流程技能包

## 是什么

Claude Trading Skills（https://github.com/tradermonty/claude-trading-skills ，MIT，3k+ stars）是给 Claude 用的交易工作流技能包：**74 个技能**（仓库内含示例共 94 个 SKILL.md），外加 5 条编排好的工作流和 5 个按用途打包的 skillset。它定位是「流程工具箱」——把市场复盘、风险管理、交易计划、交易日志和复盘改进结构化，**不下单、不当券商、不给买卖信号服务**。

八大类：选股筛选（CANSLIM、VCP、FinViz 等）、市场分析（宽度、宏观状态、加密状态）、主题与策略、组合与执行（仓位计算、下单前纪律门）、股息投资、优势研究流水线（回测）、质量与工作流等。每个技能是带 Python 实现的技能文件夹；`skills-index.yaml` 是机器可读的完整索引（类别、状态、依赖的接口、输入输出、验证状态）。

5 条工作流（workflows/）：15 分钟每日市场检查、每周组合复盘、风险允许时才跑的波段机会筛选、每笔平仓后的交易记忆循环、每月绩效复盘。

## 什么时候用

- 有自己的美股投资/交易习惯，想让 Agent 按固定纪律陪你做日常复盘：盘前看市场状态、算仓位、过一遍下单前检查清单时。
- 想系统学一套成名方法论的操作化版本时（O'Neil 的 CANSLIM、Minervini 的 VCP 都有完整的评分实现）。
- 想做策略回测且要防自欺（`backtest-expert` 专门讲成本、滑点、参数稳健性和偏差防范）时。
- 想把每笔交易的决策和结果记成可检索的日志、月度复盘时（`trader-memory-core`）。

不适合：想要现成荐股/信号的人；做 A 股/期货/加密为主的人（这套以美股为中心）；以及任何「让它替我下单」的想法——它根本没有下单能力。

## 怎么安装

只存技能文件，不用现在装。

**1. skills.sh（最短路径）**

```
npx skills add tradermonty/claude-trading-skills
```

只装需要的几个（推荐，技能面越小越可控）：

```
npx skills add tradermonty/claude-trading-skills --skill vcp-screener position-sizer pre-trade-discipline-gate
```

**2. Claude Code 手动装**

克隆仓库，把想用的技能文件夹拷进 `~/.claude/skills/` 或项目的 `.claude/skills/`。

**3. Claude 网页版**

从仓库最新 Release 下载单个技能的 `.skill` 文件，对照 `SHA256SUMS` 校验后，在 Settings → Capabilities → Skills 里上传。

数据接口：不少技能需要 **FMP（Financial Modeling Prep）API key**（技能目录页有徽章标明每个技能的接口需求：No API / FMP Required 等）；FinViz 筛选器是可选依赖。先从 `trading-skills-navigator` 开始，它会按你的目标推荐用哪条工作流、需要什么 key。

## 核心用法

- **先导航**：说清目标，让 `trading-skills-navigator` 路由到合适的技能或工作流，并确认是否需要付费 key。
- **按工作流跑，不要散着用**：每日检查 → 周复盘 → 机会筛选（带风险门）→ 交易后记忆 → 月复盘，五个 manifest 把技能顺序、决策门和产物都定好了。
- **仓位先于选股**：`position-sizer` 按风险预算算仓位，`pre-trade-discipline-gate` 在计划成形后做最后一道纪律检查。
- **回测要较真**：用 `backtest-expert` 的方法论把策略「往死里打」：计入成本和滑点、做参数稳健性测试，再谈是否可信。
- **查索引**：拿不准某个技能干什么、要什么输入，先看 `skills-index.yaml` 和官网技能目录（带接口需求徽章）。

## 注意事项

- **验证状态要看清**：`skills-index.yaml` 里每个技能的 verification 目前都标着 `not_verified`（指令契约、单元测试、金融逻辑审查、实证验证等均未完成）——把它当纪律框架用，别当已验证的盈利方法。
- 这不是投资建议工具：所有输出都是流程辅助，最终决策和盈亏都是自己的；任何技能给出的评分、筛选结果都不构成买卖依据。
- 涉及真金白银的接口 key（FMP 等）按自己的付费意愿决定；不少基础技能无 key 也能跑，先用免费面。
- 与用户现行习惯的关系：用户不炒股为主业，此包属「知道有、需要时按名取用」的储备技能，不必整包常驻。

## 相关链接

- 仓库：https://github.com/tradermonty/claude-trading-skills
- 技能目录：https://tradermonty.github.io/claude-trading-skills/en/skill-catalog/
