# Elephant-Goldfish Model — Design with an Elephant, Review with a Goldfish

Source: github.com/google/elephant-goldfish-model (Apache 2.0, ~20k stars, by Google). An open-source plugin for AI assistants built on one idea: design with an elephant, review with a goldfish. The elephant holds your project context and drafts the specification; goldfish reviewers examine the draft and the referenced source material without the earlier conversation, which exposes unstated assumptions and blind spots. You make the architectural trade-offs and approve the specification before implementing.

## When to use it

- Use it when a feature or change needs real design decisions — what happens when a delivery fails, or the same event arrives twice — before any code is written.
- Use it to review an existing design document, README, or PR plan against the live code: fresh reviewers check the design, its clarity, its fit with the code, and its implementation plan.
- Use it when a design keeps getting approved in conversation but breaks in implementation: the goldfish review is specifically built to catch the assumptions the drafter stopped noticing.
- Use the drift report when checked-in design docs may no longer match the code.
- Do not use it for a trivial change with no design decision in it, and do not treat a review as a replacement for tests or human judgment.

## How it works

| Role | Context | Responsibility |
| --- | --- | --- |
| **Elephant** | Your project, requirements, and earlier decisions | Explore the problem and draft the specification |
| **Goldfish** | The document and its referenced source material, without the earlier conversation | Find missing assumptions, unclear requirements, and implementation risks |
| **You** | The goals and constraints that matter | Resolve trade-offs, approve the design, and decide what to build |

Goldfish reviews require fresh subagent contexts. If the agent cannot create them, the review stops — a review in the same context as the draft is not a goldfish review, it is the elephant grading its own homework.

## The workflow

1. **Explore the idea** — brainstorm the feature with the agent; discuss requirements and trade-offs; fresh reviewers challenge the proposal; the agent saves the agreed direction in `concepts_brief.md`.
2. **Draft the specification** — the agent turns the brief into `design_draft.md`, pausing after each section for your feedback in chat.
3. **Review the draft** — fresh reviewers check the design, its clarity, its fit with the code, and its implementation plan across five stages. Choose which findings to address.
4. **Resolve** — work through the review findings and agree on changes.
5. **Approve, then implement** — when you approve the design, ask the coding agent to implement it. Save approved specifications under `docs/designs/`.

Each skill can also be used on its own; you do not have to follow the full sequence. The built-in draft and design-review workflow targets software specifications; for other documents, choose reviewers and standards with the review-loop skill.

## Skills

| Skill | Use it to… |
| --- | --- |
| Brainstorm | Test an idea and write a concept brief |
| Draft | Turn a brief or existing notes into a design document |
| Resolve | Work through review findings and agree on changes |
| Bootstrap | Create or update documentation for an existing codebase |
| Review | Review a design with fresh agents across five stages |
| Review loop | Run a configured group of reviewers for a specific review task |
| Drift report | Compare checked-in documents with the current source code |

## Commands (Claude Code / Antigravity; add the `/egm:` prefix)

- `/egm-brainstorm Add webhook delivery to this project.` — explore the idea; saves `concepts_brief.md`.
- `/egm-draft` — draft the specification as `design_draft.md`.
- `/egm-review design_draft.md` — review the draft; use the draft path returned by the agent.
- `/egm-review docs/designs/webhooks.md` — review an existing document against the live code, no new spec needed.
- `/egm-drift-report docs/designs/` — compare each document in the folder with the current source and report where they diverge; you decide whether to update the document or the code.
- `/egm-review-loop` — run a configured group of reviewers for a specific review task.

In Codex, select the corresponding EGM skill from the skill picker instead of typing a command.

## Using it with Muse

Muse has no EGM plugin, but the pattern maps directly onto subagents: the main agent is the elephant (it holds the project context and drafts the spec), and each goldfish reviewer is a fresh subagent spawned with only the draft and the referenced source files — never the earlier conversation. To run a review:

- Spawn one subagent per review stage or per reviewer role, each given the design document path and the source files it references, and nothing else.
- Ask each reviewer for findings as missing assumptions, unclear requirements, and implementation risks — not style notes.
- Collect the findings, resolve them with the user, and only then approve the spec for implementation.
- A review that reuses the drafting agent's context is not a goldfish review; always spawn fresh.

## Install

- Claude Code: `claude plugin marketplace add google/elephant-goldfish-model`, then `claude plugin install egm@egm`. Start a new session after installation.
- Codex CLI: `codex plugin marketplace add google/elephant-goldfish-model`, then `codex plugin add egm@egm`.
- Antigravity CLI: `agy plugin install https://github.com/google/elephant-goldfish-model`. For the Antigravity App and IDEs, run `/plugin` or see the setup guide.
- ChatGPT and Codex desktop: install the published EGM plugin from the desktop app (desktop-only listing).
- For Claude Cowork and ChatGPT Work, see the setup guide in the repo. Docs and workflow guide: [egm.dev](https://egm.dev).
- This skill only documents usage. It does not install anything on the user's machine and does not spend money or subscribe to anything.

## Notes and pitfalls

- Brainstorming and review require a session that can create fresh subagents. On Antigravity CLI 1.4.8, unprefixed command names do not complete to the prefixed form — keep the `/egm:` prefix; 1.4.10 fixes this.
- A review does not replace tests or human judgment. It finds gaps in the design; it does not prove the implementation correct.
- The ideas come from Dave Rensin's original essay on the elephant-goldfish model; the repo links it in its Learn more section.
- This is not an officially supported Google product, despite being published by Google.
