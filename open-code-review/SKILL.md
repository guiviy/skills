# Open Code Review — Deterministic + LLM Code Review

Source: github.com/alibaba/open-code-review (Apache-2.0, ~55.4k stars). An AI-powered code review CLI and agent skill, incubated from Alibaba Group's internal code review assistant — over two years it served tens of thousands of developers and found millions of defects. Hybrid architecture: deterministic pipelines + LLM agent, precise line-level comments, built-in multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible.

## When to use it

- Use it to review a git diff, a branch or whole files before merging or shipping — especially on changesets large enough that a general-purpose agent starts cutting corners or drifting line numbers.
- Use it to audit an unfamiliar codebase or directory with no meaningful diff (`ocr scan`).
- Use it when review quality must be stable and debuggable: the deterministic pipeline (file selection, bundling, rule matching, positioning, reflection) is engineering, not prompt luck.
- Do not use it as a general coding agent; it reviews, it does not write features. Do not use it on code you do not have the right to review.

## Install

- Agent skills (Claude Code, Codex, Cursor, Kimi Code or another agent that supports Agent Skills and can run local commands):
  ```
  npx skills add alibaba/open-code-review
  ```
  The skills guide your agent to install `ocr` if it is missing. Or install the CLI first:
  ```
  npm install -g @alibaba-group/open-code-review
  ```
- Prerequisites: Git >= 2.41 (diff generation, code search, repository operations). Windows, macOS and Linux supported.

## Two modes — pick one

|  | Native mode | Delegation mode |
| --- | --- | --- |
| Skill | `open-code-review` | `open-code-review-delegate` |
| Who reviews? | OCR's specialised review agent and pipeline | Your current coding agent, following OCR's review pipeline and guardrails |
| Model / auth | OCR's own provider configuration | Your host agent's existing model and authentication |
| Choose it when | You have a model endpoint for OCR and want the full pipeline | You have no separate API key, or want to use your existing agent setup |

- **No separate key? Start with delegation mode.** It skips OCR provider setup, not the host agent's own usage limits or costs. A host-agent subscription is not automatically an API credential for native mode.
- Native mode setup: `ocr config provider` (select a built-in provider or add a custom one), then `ocr config model`. The interactive UI tests connectivity after entry.

## Commands

```
cd your-project
ocr review                              # workspace mode: staged, unstaged and untracked changes
ocr review --from main                  # current branch since it diverged from main
ocr review --from main --to feature-x   # branch range (merge-base mode)
ocr review --commit abc123              # single commit
ocr review --format json --output result.json   # save results (recommended for AI host agents)
ocr scan                                # full-file scan of the whole repository
ocr scan --path internal/agent          # scan a directory or specific files
ocr session list                        # resume an interrupted review
ocr review --from main --to feature-x --resume <session-id>
ocr delegate preview                    # delegation mode: preview what OCR will hand to the host agent
ocr delegate rule src/main.go src/handler.go
```

## Why it beats a general-purpose agent

- **Precise file selection** — engineering decides exactly which files need review and which to filter, so nothing important is missed.
- **Smart file bundling** — related files are grouped into one review unit (for example `message_en.properties` + `message_zh.properties`), each bundle running as a sub-agent with isolated context; stable on very large changesets and naturally concurrent.
- **Fine-grained rule matching** — review rules are matched to each file's characteristics by template engine, more stable and predictable than language-driven rule guidance.
- **Positioning and reflection modules** — independent modules systematically improve comment location accuracy and content accuracy.
- Benchmark (AACR-Bench: 50 popular repos, 200 real PRs, 10 languages, 1,505 annotated ground-truth issues, cross-validated by 80+ senior engineers): versus general-purpose agents with the same underlying model, significantly higher precision and F1, ~1/9 of the tokens, faster — with lower recall, a deliberate trade-off favouring precision over noise.

## Notes

- Review output is structured with line-level precision; save it as JSON (`--format json --output result.json`) when another agent will act on it.
- Sessions are resumable; list them with `ocr session list` after an interruption instead of restarting from scratch.
- Full documentation lives at open-codereview.ai/docs (quickstart, installation, CLI reference, configuration).
