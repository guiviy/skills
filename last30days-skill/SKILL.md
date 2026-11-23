# Last30Days — Multi-Source Research Synthesis

Source: github.com/mvanhorn/last30days-skill (MIT, ~72.7k stars). An AI agent-led search engine that researches any topic across Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub and the web — then synthesises a grounded summary scored by what real people actually engage with, not by editors.

## When to use it

- Use it before a meeting, a build, a trip or a news brief, when you need what a person, company or topic has actually been doing in the last 30 days — not a stale bio or a press release.
- Use it for the user's morning brief and topic research: what the community is saying, what is exploding, and what the numbers behind a story are.
- Use discovery mode ("what's exploding in AI agents?") to find 5–10 velocity-ranked topics before they peak.
- Do not use it as a substitute for a single authoritative source when one exists (an official announcement, a live status page); use it to gather the social signal around that source.

## Install

- Claude Code (recommended, auto-updates via marketplace):
  ```
  /plugin marketplace add mvanhorn/last30days-skill
  /plugin install last30days
  ```
- Codex, Cursor, Copilot, Gemini CLI and other Agent Skills hosts:
  ```
  npx skills add mvanhorn/last30days-skill -g
  ```
  Drop `-g` to scope per-project.
- The runtime spec lives in `skills/last30days/SKILL.md` in the repo — that is the source of truth for the latest command and setup behaviour.

## Sources

| Source | What it tells you |
| --- | --- |
| Reddit | The unfiltered take; top comments with real upvote counts. Free, no API key. |
| X / Twitter | The hot take, the expert thread, the breaking reaction. |
| YouTube | Full transcripts searched for the quotable sentences that matter. |
| TikTok / Instagram Reels | Creator and influencer signal with spoken-word transcripts. |
| Hacker News | The developer consensus. |
| Polymarket | Odds backed by real money — put a market's odds on one line under the story it bears on. |
| GitHub | For people: PR velocity, top repos, release notes. For topics: issues and discussions. |
| arXiv / Techmeme / Yahoo Finance | Papers behind the hype, the tech-news editorial layer, the market's read on a company. |
| LinkedIn / Threads / Bluesky / Digg / DEV | Professional signal, the post-Twitter text layer, story clusters, developer articles. |
| Local corpus | Your local Markdown/text files (PDFs when `pdftotext` is on PATH), opt in with `--corpus`. |
| Web | Editorial coverage and blog comparisons — one signal of many, not the only one. |

- Zero config: Reddit, HN, Polymarket and GitHub work immediately, as do patent filings and careers pages when the topic is a company. A first-run setup wizard unlocks X, YouTube, TikTok, arXiv, Techmeme and more in about 30 seconds.
- Bring your own keys: each walled garden has its own API, tokens and auth. Availability depends on credentials, installed tools, the topic and explicit opt-ins.

## How it works

- The skill searches all sources in parallel, scores results by what real people actually engaged with (upvotes, likes, views, money on Polymarket), and an agent judge synthesises it into one brief.
- A Reddit thread with 1,500 upvotes outranks a blog post nobody read; a TikTok with 3.6M views says more about cultural relevance than a press release.
- Company runs also read the careers page (hiring signals for unannounced work) and new US patent filings (patent secret signals), and put the share-price move next to the S&P 500 for listed companies.

## Usage

```
/last30days <topic or person>
/last30days what's exploding in AI agents?
/last30days Apple --hiring-signals
```

- Ask `/last30days` to include the sources you need; pass `--search <source>` to opt into sources such as `devto`, `dripstack` or `xhs` (Xiaohongshu needs a logged-in browser plugin or local `xiaohongshu-mcp` service).
- Every claim in the brief should carry its source and its engagement number; a claim with neither is a weak claim.

## Notes

- Google aggregates editors; this searches people. That is the point — and the limit: social signal is noisy, so cross-check a load-bearing claim against a primary source before repeating it as fact.
- Some sources need a login or a key and may be rate-limited; if a source is unavailable, say so rather than silently dropping it from the brief.
- Respect each platform's terms; the skill reads public posts and transcripts, it does not scrape private content.
