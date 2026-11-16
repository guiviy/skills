# Worktrunk — Git Worktree Management for Parallel AI Agents

Source: github.com/max-sixty/worktrunk (MIT OR Apache-2.0). A CLI that makes git worktrees as easy as branches, built for running several AI agents in parallel without them stepping on each other's changes.

## What it solves

- Git worktrees give each agent its own working directory, but plain git worktree UX is clunky: starting one means typing the branch name three times and managing paths by hand.
- Worktrunk addresses every worktree by branch name and computes paths from a configurable template, so `wt switch feat` replaces `git worktree add -b feat ../repo.feat && cd ../repo.feat`.
- It adds the workflow layer plain git lacks: hooks on create/merge, LLM commit messages, one-command merge, shared build caches, per-worktree dev-server ports, and CI status per branch.

## When to use it

- Running two or more AI agents (Claude Code, Codex, or others) on the same repo at the same time — one worktree per agent, one task per worktree.
- Starting a feature, fix, or experiment that should not touch the main working directory.
- Reviewing a PR branch quickly without stashing or switching branches in the main checkout.
- Any repo where parallel branches are worked on side by side and each needs its own build state.

## Install

- Homebrew (macOS & Linux): `brew install worktrunk && wt config shell install`
- Cargo: `cargo install worktrunk && wt config shell install`
- Windows: `winget install max-sixty.worktrunk` — installs as `git-wt` because `wt` collides with Windows Terminal; run `git-wt config shell install` (or disable the Terminal alias to use `wt`).
- Arch Linux: `sudo pacman -S worktrunk && wt config shell install`
- Conda / Pixi: `conda install -c conda-forge worktrunk && wt config shell install`
- Shell integration (`wt config shell install`) is required for commands that change directories, such as `wt switch`.
- Full documentation: [worktrunk.dev](https://worktrunk.dev)

## Core commands

- Create a worktree and switch into it: `wt switch --create feature-auth` — creates the branch from main and a worktree at a path like `~/repo.feature-auth`.
- Switch between worktrees by branch name: `wt switch feat` (also accepts the worktree path).
- List worktrees with status: `wt list` — shows branch, staged changes, ahead/behind, unpushed commits, and the latest commit; `wt list --full` adds CI status and AI-generated summaries per branch.
- Launch an agent in a fresh worktree in one command: `wt switch -x claude -c feature-a -- 'Add user authentication'` — `-x` runs a command after switching, arguments after `--` are passed to it. Repeat for feature-b, feature-c to run agents in parallel.
- Check out a PR directly: `wt switch pr:123`
- Commit the staged changes: `wt step commit` (can generate the commit message from the diff with the LLM commit feature).
- Merge back and clean up: `wt merge main` — generates a commit message, commits, squashes or rebases onto main, fast-forward merges, then removes the worktree and branch in the background.
- Remove the current worktree and branch: `wt remove` (after the PR is merged, or when the work is done).
- Run `wt --help` or `wt <command> --help` for the full CLI reference.

## Workflow automation

- Hooks: run commands on create, pre-merge, post-merge, and other events — use them to install dependencies or start dev servers automatically when a worktree is created.
- Shared build caches: ten worktrees can share `target/`, `node_modules/`, and similar directories without rebuilding or copying them (copy-on-write on APFS, btrfs, and XFS), so parallel agents do not each pay a full build.
- Dev server per worktree: the `hash_port` template filter gives each worktree a unique port, so parallel dev servers never collide.
- Aliases and per-branch variables: define custom `wt <name>` commands and branch-scoped state for hook templates.
- Interactive picker: browse worktrees with streaming CI status and diff, log, PR, and comment previews.

## Notes and pitfalls

- One agent per worktree, one task per worktree: never point two agents at the same worktree or the same branch — that is the conflict worktrees exist to prevent.
- Merge from the feature worktree, not from main: `wt merge main` runs while you are in the feature worktree and merges it into main, then switches you back to main.
- `wt remove` deletes the branch as well as the worktree; make sure the work is merged or pushed before removing.
- Worktree paths follow a template (default `~/repo.<branch>` style); if paths surprise you, check the configured path template before scripting around them.
- This skill only documents usage. It does not install Worktrunk on the user's machine and does not spend money or subscribe to anything.
