# Modern Web Guidance — Current Web Best Practices for Coding Agents

Source: github.com/GoogleChrome/modern-web-guidance-src (Apache-2.0, ~10.2k stars). A set of skills that embed web platform expertise, best practices and browser compatibility data directly into coding agents, stewarded by the Google Chrome, Microsoft Edge, Mozilla Firefox and MDN teams. It steers agents away from legacy patterns toward solutions that use the modern web platform.

## When to use it

- Use it whenever a coding agent writes or updates web code — pages, components, styles, forms — so it uses native, high-performance platform features instead of bloated JavaScript or legacy patterns from old training data.
- Use it before building or restyling a site (for example the user's aivorka.com landing page or a web artifact): search for the feature first, then write the code the guide shows.
- Use `legacy-scan` on an existing codebase to find legacy patterns worth modernising.
- Do not use it as a general web tutorial; it is a lookup for specific features, written to be token-efficient — it prunes content models already know.

## Install

- Quickstart (requires Node.js 22 or later):
  ```
  npx modern-web-guidance@latest install
  ```
  Runs an interactive wizard to install the guidance into your agent.
- Try it without installing:
  ```
  npx modern-web-guidance@latest search "animate a dialog modal backdrop"
  npx modern-web-guidance@latest retrieve "animate-to-from-top-layer"
  npx modern-web-guidance@latest legacy-scan .
  ```
- The source repo is `modern-web-guidance-src` (code and docs for authoring and evaluating the contents); the published package is `modern-web-guidance`.

## What's included — 262 modern web features

- **CSS & Layout (140 features):** container queries, subgrid, `oklch` / Lab and LCH colour, `text-wrap: balance` / `pretty`, `@scope`, `@starting-style`, cascade layers, nesting, anchor positioning, scroll-driven animations, view transitions, `light-dark()`, `color-mix()`, `field-sizing`, `interpolate-size`.
- **HTML & DOM (37 features):** Popover API, dialogs, `inert`, autonomous custom elements, `::details-content`, `:user-valid` / `:user-invalid`.
- **JavaScript & APIs (85 features):** View Transitions, `scheduler.yield`, Interaction to Next Paint (INP) diagnostics, built-in AI (native translation, summarisation, language detection), Web Animations.
- **Disciplines:** user experience, CSS layout, performance, forms & UI, accessibility, built-in AI, plus privacy, PWA, security, UI atoms/behaviours/components, visual design, wasm and webmcp guides.
- **Safe adoption:** every guide covers responsible fallbacks — sensible, lightweight fallbacks instead of heavy polyfills or legacy libraries.

## How to use it in a task

1. Search for the feature before writing code: `npx modern-web-guidance@latest search "<what you want to build>"`.
2. Retrieve the guide by ID and follow its implementation pattern, including its fallback.
3. Prefer the platform-level API over a library when the guide shows one — the browser optimises it and it usually carries accessibility affordances for free.
4. After a change, re-run `legacy-scan` on the touched files to catch regressions to legacy patterns.
5. Check the eval dashboard (linked from the repo README) when you need evidence that a guide actually improves agent output.

## Notes

- Guides are calibrated by evals and pruned regularly; a guide that disappears in an update was usually merged or superseded, so re-search rather than quoting a stale ID.
- Browser compatibility data is part of each guide — read the support note before shipping a feature that needs a fallback for older browsers.
- Project configuration lives in `.mwgrc`; use it to pin which guides apply to a given project.
