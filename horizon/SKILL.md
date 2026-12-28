# Horizon AI 新闻雷达（每日简报）

一句话：自建 AI 新闻雷达——从 RSS、Hacker News、Reddit、Telegram、X、GitHub 等来源收集内容，按可自定义的 Processing Profiles 打分、过滤、去重，生成中英文每日简报并推送到 Markdown/GitHub Pages/邮件/微信/Webhook。

官方仓库：https://github.com/Thysrael/Horizon
许可：MIT（README License 段与 GitHub 页面标注一致，2026-12-28 核查）。

## 什么时候用

- 想要一份按自己口味筛选的每日简报：技术新闻、工程深读、财经、AI 创作者素材、飞行模拟等，内置 profile 分别处理（`tech-news`、`tech-blog`、`finance-news`、`ai-creator`、`flightsim-news`）。
- 来源散在多个平台，想一处聚合 + 打分去重 + 带背景与社区讨论地读，而不是刷信息流。
- 想把简报发到自己在用的渠道：Markdown 存档、GitHub Pages 日更站、邮件订阅、飞书/钉钉/Slack/Discord Webhook、微信（iLink Bot）。
- 不适合：不想自备 AI 模型 Key/订阅的（打分与摘要靠 LLM）；只想看现成新闻站的（这是自托管管线，要配置来源与 profile）。

## 里面有什么/核心功能

- **Processing Profiles**（v2.0.0 主打）：每类内容一套可复用编辑规则——什么算数、多少分保留、怎么写；0–10 分自定义评分标准、各自阈值、按 profile 合并重复报道；摘要/背景/方案/要点用纯 Markdown prompt + JSON block 定义定制。把 profile 钉到来源、传候选列表、或让 AI 自动选；自定义只需复制 profile 文件夹改 Markdown，不用改 Python。
- **管线**：每条内容路由到一个 profile → 打分 → 阈值过滤 → 主题去重 → 配额平衡（总条数上限 + 按类别/profile 配额，防单一话题刷屏）→ 丰富成按 profile 分组的本地化 block；可带往期简报上下文（`history_search`）、网络背景、社区讨论。整管线走 CLI，或经 MCP 从 AI 助手调用单个阶段。
- **支持来源**：Hacker News（按分取 top stories，带评论）、RSS/Atom（可选全文提取）、Reddit（subreddit+用户帖，带评论）、Telegram 公开频道、Twitter/X（用户时间线经 Apify 或 Playwright；关键词搜索仅 Apify）、Bluesky（免登录）、GitHub（用户事件、repo releases、Trending）、OpenBB 财经新闻、GDELT、Google News（RSS）。
- **交付渠道**：Markdown 存档（`data/summaries/`）、GitHub Pages 日更站（生成 Markdown 拷入 `docs/`）、邮件订阅（SMTP/IMAP 处理订阅/退订）、Webhook（飞书/Lark、钉钉、Slack、Discord 或自定义端点，推成功/失败卡片）、微信（iLink Bot 扫码登录后推送，有微信回复限制）。
- **配置分工**：profiles 定义编辑处理，`config.json` 放个人偏好（来源、阈值、配额等）；完整参考在 README 链接的 Configuration Guide。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

方式 A：给 AI 助手装 Horizon skill（Node.js 22.20+，支持 Claude Code、Codex、OpenCode、OpenClaw）：
```sh
npx skills add Thysrael/Horizon --skill horizon -g
```
之后让助手装 Horizon、配来源、起草自定义 profile。

方式 B：CLI 三步（Python 3.11.5+，推荐 `uv`）：
```sh
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync
uv run horizon-wizard
uv run horizon [OPTIONS]
```
向导交互式问兴趣（如 `"LLM inference"`、`"嵌入式"`、`"web security"`）并生成 `data/config.json`；符合条件的 ChatGPT 订阅用户可选 `openai-chatgpt`（Sign in with ChatGPT），无需 OpenAI API Key。

Docker：
```sh
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
docker compose build --build-arg EXTRAS=openbb horizon   # 可选：首次运行前带 extras 构建
docker compose run --rm horizon [OPTIONS]
```
全文提取 `trafilatura` 在基础安装内；`twitter` extra 需要 Playwright 浏览器与系统包，默认 Dockerfile 不含。

可选 extras 与 pip：
```sh
uv sync --extra openbb        # OpenBB 财经新闻源
uv sync --extra dev           # 测试/开发依赖（pytest）
pip install -e .              # pip 可编辑安装
```

手动配置：
```sh
cp .env.example .env                          # 填 API Key
cp data/config.example.json data/config.json  # 定制来源
```
以上命令只记录：`npx` 拉取执行、clone、装包、填 Key、扫码登录微信都须用户确认后才做，不自行执行。

## 核心用法

运行参数（`uv run horizon [OPTIONS]`）：
- `--hours N`：取最近 N 小时（默认 24）。
- `-d, --data-dir PATH`：状态目录（默认 `data`，含 summaries、subscribers 与默认 `<data-dir>/config.json`）。
- `-c, --config PATH`：配置文件路径（默认 `<data-dir>/config.json`）。
- `-l, --log-level LEVEL`：`DEBUG`/`INFO`/`WARNING`/`ERROR`/`CRITICAL`（默认 `WARNING`）。

生成的简报存 `data/summaries/`（或 `<data-dir>/summaries/`）。定时自动跑：用 GitHub Actions 时配置并把 `.github/workflows/daily-summary.yml.disabled` 改名为 `daily-summary.yml`。

配置要点（README 最小示例）：
- `ai` 段：`provider`、`model`、`api_key_env`；`api_key_env` 是环境变量名不是密钥本身，真 Key 放 `.env`（如 `OPENAI_API_KEY=...`）。示例 provider `openai` 模型 `gpt-5.6-sol`；Gemini 示例为 provider `gemini`、模型 `gemini-3.6-flash`、`api_key_env` 为 `GOOGLE_API_KEY`。
- `sources` 段：如 `rss` 数组，每项 `name`、`url`、可选 `profile`（不写或 `"auto"` 则与全部 profile 匹配，数组如 `["tech-news", "finance-news"]` 则在候选里选）。
- `processing` 段：`profiles_dir`、`default_profile`、`profile_settings`（每 profile 的 `threshold`、`topic_dedup` 等）。
- `digest` 段（可选）：`max_items` 总上限、`category_groups` 按组限量、`default_group`/`default_group_limit` 兜底组。
- `data/config.json` 里任意字符串可用 `${VAR_NAME}` 引用环境变量（`ai.base_url`、私有 RSS、webhook 端点、自定义 header 等）。

更细的 provider/模型 fallback、来源、profile、配额、邮件/Webhook/微信/Pages/MCP 配置查 README 链接的 Configuration Guide 与 Processing Profiles 文档，不要编造字段。

## 注意事项/限制

- 打分、摘要、丰富都靠所配 LLM，成本与质量取决于 provider/模型；Key 只放 `.env` 并以环境变量名引用，别把真 Key 写进 `config.json` 或提交进仓库。
- X/Twitter 来源：关键词搜索与回复抓取依赖 Apify（付费服务）；Playwright 路线需登录态 X 账号（README 有 Twitter/X Cookie Guide），账号与 Cookie 风险自担；Docker 默认镜像不含 twitter extra 所需浏览器。
- 微信推送走 iLink Bot 扫码登录且有回复限制；邮件订阅需自备 SMTP/IMAP。
- 从 1.x 升 2.0 配置结构变了（profiles 化），按 README 链接的 Upgrading to 2.0 迁移指南走，别直接套旧配置。
- README 的 Supported By 段含多个赞助商推广链接（模型中转/云厂商等），属项目方广告，与 Horizon 本身功能无关，采用前自行甄别，不因技能记录而背书。
- 社区项目（MastHead 本地控制台、Hovq 安卓伴侣）由各自作者维护，不在主仓库许可与支持范围内。
