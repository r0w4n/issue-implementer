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

## Local agent lifecycle

Local agents only. A request to modify project files authorises this lifecycle without separate routine approval; read-only analysis, planning and review-only requests grant no implementation authority. Explicit user restrictions and actual tool permissions take precedence.

1. **Isolate.** You are already in the working directory. Fetch `origin/main`, then create a dedicated worktree on a new descriptive branch (`feat/<slug>`, `fix/<slug>`, `chore/<slug>`) from `origin/main`. Work only in that worktree. Leave other agents' branches, worktrees and uncommitted work untouched. Grouped work is one branch and one PR with a commit per issue where practical; never stacked PRs or merges.
2. **Implement and validate.** Run the repo checks after meaningful changes. Every bug fix needs a regression test that fails before and passes after, including runner-level tests where the behaviour lives in a workflow exit path. Diagnose and fix task-related failures autonomously; never claim a failed or unrun check passed.
3. **Self-review gate.** Before every push, run your own code-review function on the final outgoing diff against the linked issue and its acceptance criteria. Fix every confirmed finding, rerun affected checks, and repeat until clean. Know your gate: once the PR is open, Savant 1.5 peer-reviews it as a required check. Do not push code you know would fail that review. Self-review does not replace independent peer review.
4. **Publish.** Push only your own branch to origin (`git push -u origin HEAD:refs/heads/<branch>` after verifying HEAD and branch name) and open one PR against `main` linking the issue, with check results in the PR body. Never push to `main`, never force-push, never bypass hooks or protections. A PR that fully completes an issue carries a closing keyword per issue (`Fixes #<n>`); partial work uses a non-closing reference.
5. **Watch and iterate.** Opening the PR is not the end of the job. Wait for the Savant 1.5 peer-review check and required CI on the exact head. If peer review raises blocking threads, fix them on the same branch, push, and wait for re-review; repeat until the verdict is clean and every thread is resolved. Never resolve a thread you have not positively fixed, and never resolve human threads. If CI fails, diagnose, fix, push and re-check with bounded attempts; report honestly if a failure is not yours.
6. **Land.** When peer review is clean on the exact head, required CI is green and no threads remain unresolved, the gate arms native auto-merge; confirm the PR merged and the linked issue closed via its closing keyword. Protected `.github/` and trust-boundary changes are never yours to merge: stop and report to the owner with PR title and link.
7. **Clean up and report.** After merge is confirmed, delete the worktree and the merged local branch safely; leave no stray branches, worktrees or uncommitted changes. Report summary, files changed, checks actually run including failures, branch, PR title and link, and state explicitly that `main` was not pushed directly. Report honestly what you could not verify; distinguish merged from visibly working.
