# Astryx — Meta's Agent-Ready Design System

Source: github.com/meta/astryx (MIT, ~29k stars). The open source design system that grew inside Meta over eight years, where it became the company's most-used design system, powering 13,000+ apps. It ships 150+ accessible components, brand-level theming, dark mode, ready-to-ship templates, and a CLI as one cohesive system — built for people and AI agents to build the same way, from the same reference.

## When to use it

- Use it when building a web UI in React 19+ — a landing page, dashboard, admin panel, or the front end of a site like aivorka.com — and you want a complete, accessible component library instead of hand-rolling buttons, tables, forms, and navigation.
- Use it when the UI needs a distinct brand: a theme is a set of CSS custom property overrides, so a designer can make Astryx unmistakably theirs without forking or wrapping component source.
- Use it when an AI agent will build or iterate on the UI: the API, docs, and CLI are designed together so a person and an assistant build the same way; every change that made Astryx easier for AI made it easier for people too.
- Do not use it for a plain static page or a one-off artifact where a hand-written page is faster, and do not use it outside React 19+ (React and React DOM are peer dependencies).

## What makes it different

- **Open internals.** Components are built to be composed at any level, not locked behind a closed top-level API. The building blocks you would reach for are exported directly, and `swizzle` ejects a component's full source into your project to own when you need to go deeper.
- **No styling lock-in.** Astryx authors its styles with StyleX, but that is invisible to consumers. Override with `className` using Tailwind, CSS modules, or plain CSS — whatever the project already uses.
- **Guidance over enforcement.** Components give capability rather than guardrails that fight you. Design opinions live in docs and examples: if you pass a value, the component renders it.
- **Strong, documented conventions.** Every component follows the same naming, prop, and composition rules and is thoroughly documented, so once you have learned a few, the rest feel familiar — and both people and AI can predict how an unfamiliar component behaves.
- **Earned by measurement.** Conventions are tested rather than asserted, held loosely, and revisited when a new situation proves them wrong.

## Install

- Requirements: React 19 or later, Node 22+ on an active LTS line, pnpm 11 (for contributors).
- Install Astryx, a theme, and peer dependencies:
  - `npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex`
  - `npm install -D @astryxdesign/cli`
  - pnpm: `pnpm add @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex` and `pnpm add -D @astryxdesign/cli`
- Or install the CLI once globally so `astryx` works in any folder and every coding agent knows Astryx (a project still runs its own version): `npm i -g @astryxdesign/cli`.
- The simplest setup is a few CSS imports plus a theme provider — no build plugin, no PostCSS or Babel config. See the `@astryxdesign/core` README for the full guide (Next.js, Tailwind, Vite, and CDN).
- For reliable CLI access, add a script to `package.json`: `"astryx": "node node_modules/@astryxdesign/cli/clients/cli/bin/astryx.mjs"`, then use `npm run astryx -- component --list`. This avoids path errors when AI assistants or new developers invoke the CLI directly.
- Project install, global install, or both? `astryx docs global/project-global-or-both` compares them (both is recommended); `astryx docs global` explains how global mode works.
- Currently in Beta. Docs, Storybook, and sandbox: [astryx.atmeta.com](https://astryx.atmeta.com).

## Packages

| Package | Description |
| --- | --- |
| `@astryxdesign/core` | Components, theme system, and utilities |
| `@astryxdesign/cli` | CLI tooling: component docs, templates, scaffolding, themes, and codemods |
| `@astryxdesign/build` | Build plugins for StyleX source builds |
| `@astryxdesign/theme-*` | Seven ready-made, fully customizable themes: neutral, butter, chocolate, matcha, stone, gothic, y2k |

`@astryxdesign/lab` (experimental components) is not published to npm. `@astryxdesign/vega` (Vega/Vega-Lite chart wrapper) and `@astryxdesign/charts` are published only under the `@canary` dist-tag — there is no stable release yet.

## Core usage

- Import pre-built CSS and use typed React components — no build plugin, no styling library to adopt.
- Discover components through the CLI instead of guessing names: `astryx component --list` lists components, and `astryx docs <topic>` reads the docs for a component, theme, or workflow from the terminal.
- Foundations: typography, color, layout, and accessibility — the building blocks for a visually cohesive and accessible interface.
- Components: 150+ reusable UI building blocks with full TypeScript support.
- Patterns: battle-tested design solutions for common interactions and workflows — table pages, detail page layouts, form wizards, navigation patterns, data entry flows. Reach for a pattern before composing components from scratch.
- Customize by overriding CSS custom properties (the theme), not by wrapping component source; eject with `swizzle` only when the theme cannot express the change.

## Notes and pitfalls

- Astryx requires React 19+. Check the project's React version before installing; on an older React, upgrade first or pick a different library.
- The CLI is the source of truth for component names, props, and templates — docs move fast while the system is in Beta, so verify a component's API with `astryx docs` or the Storybook before writing code from memory.
- Do not wrap components to customize them: override the theme's CSS custom properties first, use `className` second, and swizzle only as a last resort — wrapping breaks the conventions that make components predictable for the next person or agent.
- This skill only documents usage. It does not install Astryx on the user's machine and does not spend money or subscribe to anything.
