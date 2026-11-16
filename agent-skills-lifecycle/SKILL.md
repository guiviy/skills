# Agent Skills Lifecycle — Production-Grade Engineering Skills for AI Coding Agents

Source: github.com/addyosmani/agent-skills (MIT, ~118k stars, by Addy Osmani). A pack of 25 production-grade skills that encode the workflows, quality gates, and best practices senior engineers use — packaged so an AI agent follows them consistently across every phase of development, from idea to launch. Skills are process, not prose: each one is a step-by-step workflow with checkpoints, anti-rationalization tables, and evidence requirements.

## When to use it

- Use it when building or changing anything that will live in production: the pack covers the whole lifecycle — define, plan, build, verify, review, ship — instead of leaving quality to chance.
- Use it when a task is big enough to need a spec, a plan, tests, and a review before merge; do not use it for a trivial one-file script or a throwaway experiment.
- Use individual skills on demand (for example `code-review-and-quality` before a merge, or `doubt-driven-development` when a confident-looking output is cheaper to verify now than to debug later) without running the full lifecycle.
- Use it alongside the `superpowers` and `spec-kit` skills already in this library: Superpowers is the forced day-to-day dev workflow and Spec Kit is the spec-first toolkit; this pack adds the full quality-gate layer (review, simplification, security, performance, deprecation, observability) and the specialist reviewer personas. When they conflict, follow the most specific skill for the phase you are in.

## The lifecycle

```
DEFINE          PLAN           BUILD          VERIFY         REVIEW          SHIP
Idea     ───▶   Spec    ───▶   Code    ───▶   Test    ───▶   QA      ───▶   Live
Refine          PRD            Impl           Debug          Gate           Go
```

Slash-command entry points (Claude Code plugin; other agents invoke the skill by name): `/spec` define, `/plan` plan, `/build` build, `/test` prove it works, `/constraints` set the quality bar, `/review` review before merge, `/webperf` audit web performance, `/code-simplify` simplify, `/ship` ship. `/build auto` generates the plan and implements every task in a single approved pass — approval happens once, verification still runs per task and pauses on failures.

## All 25 skills

### Meta — discover which skill applies

- `using-agent-skills` — maps incoming work to the right skill workflow and defines shared operating rules. Start here when unsure which skill applies.

### Define — clarify what to build

- `interview-me` — one-question-at-a-time interview that extracts what the user actually wants instead of what they think they should want, until ~95% confidence. Use when the ask is underspecified.
- `idea-refine` — structured divergent/convergent thinking to turn vague ideas into concrete proposals.
- `spec-driven-development` — write a PRD covering objectives, commands, structure, code style, testing, and boundaries before any code.
- `constraint-driven-development` — interview for a quality bar with sane default thresholds, write it to CONSTRAINTS.md, place each check by cost, and catch agents silencing checks or skipping tests to get green.

### Plan — break it down

- `planning-and-task-breakdown` — decompose specs into small, verifiable tasks with acceptance criteria and dependency ordering.

### Build — write the code

- `incremental-implementation` — thin vertical slices: implement, test, verify, commit. Feature flags, safe defaults, rollback-friendly changes.
- `test-driven-development` — red-green-refactor, test pyramid 80/15/5, test sizes, DAMP over DRY, the Beyonce Rule, browser testing.
- `context-engineering` — feed agents the right information at the right time: rules files, context packing, MCP integrations.
- `source-driven-development` — ground every framework decision in official documentation: verify, cite sources, flag what is unverified.
- `doubt-driven-development` — adversarial fresh-context review of every non-trivial decision in flight: CLAIM → EXTRACT → DOUBT → RECONCILE → STOP, with optional user-authorized cross-model escalation. Use when stakes are high (production, security, irreversible) or a confident output is cheaper to verify now than to debug later.
- `frontend-ui-engineering` — component architecture, design systems, state management, responsive design, WCAG 2.1 AA accessibility.
- `api-and-interface-design` — contract-first design, Hyrum's Law, One-Version Rule, error semantics, boundary validation.

### Verify — prove it works

- `browser-testing-with-devtools` — Chrome DevTools MCP for live runtime data: DOM inspection, console logs, network traces, performance profiling.
- `debugging-and-error-recovery` — five-step triage: reproduce, localize, reduce, fix, guard. Stop-the-line rule, safe fallbacks.

### Review — quality gates before merge

- `code-review-and-quality` — five-axis review, change sizing (~100 lines), severity labels (Nit / Optional / FYI), review speed norms, splitting strategies.
- `code-simplification` — Chesterton's Fence, Rule of 500, reduce complexity while preserving exact behavior.
- `security-and-hardening` — OWASP Top 10 prevention, auth patterns, secrets management, dependency auditing, three-tier boundary system.
- `performance-optimization` — measure-first approach: Core Web Vitals targets, profiling workflows, bundle analysis, anti-pattern detection.

### Ship — deploy with confidence

- `git-workflow-and-versioning` — trunk-based development, atomic commits, change sizing (~100 lines), the commit-as-save-point pattern.
- `ci-cd-and-automation` — Shift Left, Faster is Safer, feature flags, quality gate pipelines, failure feedback loops.
- `deprecation-and-migration` — code-as-liability mindset, compulsory vs advisory deprecation, migration patterns, zombie code removal.
- `documentation-and-adrs` — Architecture Decision Records, API docs, inline documentation standards; document the *why*.
- `observability-and-instrumentation` — structured logging, RED metrics, OpenTelemetry tracing, symptom-based alerting; instrument as you build.
- `shipping-and-launch` — pre-launch checklists, feature flag lifecycle, staged rollouts, rollback procedures, monitoring setup.

## Specialist personas

Pre-configured reviewers for targeted checks: `code-reviewer` (senior staff engineer, five-axis review), `test-engineer` (QA specialist, test strategy and the Prove-It pattern), `security-auditor` (vulnerability detection, threat modeling, OWASP), `web-performance-auditor` (Core Web Vitals audit, Quick/Deep modes, metric-honesty rule; run via `/webperf`). Personas compose with skills; personas do not invoke other personas.

## Reference checklists

Quick-reference material the skills pull in when needed: `definition-of-done.md` (project-wide standing bar vs per-task acceptance criteria), `testing-patterns.md`, `security-checklist.md`, `performance-checklist.md`, `accessibility-checklist.md`, `observability-checklist.md`, `orchestration-patterns.md`.

## Install

- Fastest path, any agent, via the skills CLI (installs into 70+ agents):
  - `npx skills add addyosmani/agent-skills` — install all 25 skills
  - `npx skills add addyosmani/agent-skills --list` — browse before installing
  - `npx skills add addyosmani/agent-skills --skill code-review-and-quality` — one skill only
- Claude Code plugin: `/plugin marketplace add addyosmani/agent-skills`, then `/plugin install agent-skills@addy-agent-skills`. If SSH clone fails, use the HTTPS URL or set `git config --global url."https://github.com/".insteadOf git@github.com:`.
- Codex: `codex plugin marketplace add addyosmani/agent-skills`, then `codex plugin add agent-skills@agent-skills`; invoke skills with `@` (for example `@spec-driven-development`).
- Gemini CLI: `gemini skills install https://github.com/addyosmani/agent-skills.git --path skills`.
- Antigravity CLI: `agy plugin install https://github.com/addyosmani/agent-skills.git`.
- OpenCode: copy skills to `.opencode/skills/` (or `~/.config/opencode/skills/`), add a project-local `AGENTS.md`.
- Other agents: skills are plain Markdown and work with any agent that accepts instruction files; see `docs/getting-started.md` in the repo.
- This skill only documents usage. It does not install anything on the user's machine and does not spend money or subscribe to anything.

## Design rules that make the pack work

- **Process, not prose.** Follow the steps, checkpoints, and exit criteria; do not skim a skill as background reading.
- **Anti-rationalization.** Every skill lists the excuses agents use to skip steps ("I'll add tests later") with rebuttals. When you catch yourself reaching for one, the skill has already answered it.
- **Verification is non-negotiable.** Every skill ends with evidence requirements — tests passing, build output, runtime data. "Seems right" is never sufficient.
- **Progressive disclosure.** `SKILL.md` is the entry point; supporting references load only when needed.
- **Change sizing.** Keep changes around ~100 lines per review unit; split bigger work before review, not during it.

## Notes and pitfalls

- Installing one skill with `npx` copies only `skills/<name>/`, not the repo-level `references/` directory, so paths to shared checklists break. For the full pack, install the whole repo, clone it, or copy the needed checklist into a `references/` directory inside the installed skill.
- Skills activate automatically based on what you are doing (designing an API triggers `api-and-interface-design`, building UI triggers `frontend-ui-engineering`); you do not need to invoke them by name every time.
- The repo's `docs/comparison.md` gives an honest side-by-side with Superpowers and Matt Pocock's skills if you need to decide which pack fits a project.
- The pack's principles come from Google's engineering culture (Hyrum's Law, the Beyonce Rule, trunk-based development, Shift Left); treat them as defaults to follow, not trivia to quote.
