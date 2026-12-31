# AGENTS.md

## Authoritative specification

The specification for this repository lives in issue #1. That issue is the single source of truth, and AGENTS.md never restates it. If this file and issue #1 differ, issue #1 wins.

## Boundary

issue-implementer implements one authorised delivery generation only. Planning, admission/WIP/priority, review judgement, and merge authority belong to other components: issue-planner, dispatcher, peer-review-action, and GitHub rulesets/auto-merge.

## Invariants

- Never stacked PRs.
- One authoritative PR per delivery generation.
- Protected and trust-boundary changes are owner-merged.
- Closing keywords are used only when a PR fully completes its issue.
- No opt-in switches.
- Fail closed and legibly.
- Expenditure is bounded and never self-replenished.
- Never resolve reviewer or human threads.

## Lifecycle

- The local agent works in a worktree on a new branch from main.
- It self-reviews and fixes findings before pushing.
- It opens one PR.
- It watches for review comments and iterates until the issue is closed.
- It deletes the worktree when done.
- There is currently no peer-review gate, no CI, and no workflows in this repository. Until a peer-review gate exists here, the owner merges PRs.

## Merge authority

Ordinary PRs merge only under the rules above; protected paths are always owner-merged. Because no peer-review gate exists in this repository yet, the owner merges PRs.
