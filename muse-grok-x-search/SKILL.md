# Grok X 搜索 — 经 Grok Build 查 X 讨论

来源：github.com/kgmkm/muse-grok-x-search（MIT，2026-12-13 核实）。Muse 内置社交搜索覆盖 Instagram/Facebook/Threads 但不含 X，这个技能调 xAI 的 Grok Build CLI，用其内置 x_search 搜 X 公开帖子。

## 前提（决定它现在能不能用）

- 需要 Grok Build CLI + 能用 Grok Build 的账号：SuperGrok / X Premium 家族订阅，或付费的 `XAI_API_KEY`。没有免费路线。
- 用户尚未授权安装或登录，本技能仅记录方法；真要用，先确认他有相应订阅并愿意登录，不替他注册、不花钱。
- **版本坑（仓库 2026-12-01 实测）**：Grok Build 2.x“unified”构建的 X 搜索不可用（登录走 Cursor 侧、权益判定不在 Grok 账号上，报 “X search is not available for this account”）。必须停留在独立 1.x CLI（1.0.97 实测可用），不要让更新迁到 unified 通道。

## 工作流（提炼自仓库 SKILL.md，未执行）

1. CLI 装在 `~/.grok/bin/grok`，shell 里先把该目录加进 PATH；安装只用 x.ai 官方安装器，跑之前先读脚本确认只写 home 目录。
2. 每次搜索前先 `grok models` 查登录态：打印 “You are logged in with grok.com” 才算登录；“You are not authenticated” 是会话过期，属日常现象不是装坏了。
3. 登录走 `grok login --device-code`：用户在场时后台启动，把 URL 和码给他，他在自己设备上用自己的 X 账号批准。绝不索要或代输 X 密码/验证码，绝不读 `~/.grok/auth.json`。
4. 搜索用无头模式一条问题一次：`grok --no-subagents --max-turns 6 --reasoning-effort low -p "<提示>"`，实测约 26 秒。
5. 提示词必须写全：指定用 X Search（只要 X 时跳过网页搜索）；确切话题/账号/话题标签 + 日期范围；明文禁止一切写操作（发帖、回复、点赞、转发、关注），声明只读；要有限条代表性帖子，每条带日期、账号、简短摘要和 x.com 直链；找不到就诚实说找不到，不许编帖子；用用户的语言回答。
6. 结果可能复用时把全文存进 workspace。

## 成本与可信度

- 每次搜索消耗 Grok 订阅额度，保持低频、窄范围、低推理强度；默认模型即可，廉价快速模型未经 x_search 质量验证。
- 返回的是 Grok 的摘要，不是原文：重要判断回帖子 URL 核对原文；引用他人帖子只引短句并标注账号与链接。
- 搜不到先放宽关键词/日期、核对拼写，不要重复同查询烧额度。

## 与现有工具的关系

- 日常网页查证用内置 browser.search，IG/FB/Threads 用内置社交搜索；只有“X 上的人怎么说”这一类问题才需要它。
- last30days-skill 是多源（Reddit/X/YouTube 等）综合简报，适合看全网声量；本技能是直查 X 原生讨论与引用回复，适合看某条帖子/发布后的即时反应。两者重叠时优先已能用的，不为 X 单独开付费订阅，除非用户明确要。
