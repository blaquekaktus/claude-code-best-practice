---
description: Shepherd an open PR to production — auto-fix failing CI, address review comments, rebase when behind, and report status. Designed to run unattended on /loop.
argument-hint: [pr-number]
---

# /babysit — PR Shepherd

Drive one open pull request toward merge without supervision. Each run is one
pass of the loop: assess state, take the smallest corrective action, report,
and stop. The `/loop` wrapper re-invokes this command on its interval.

Usage:

- `/babysit` — babysit the PR for the current branch
- `/babysit 1234` — babysit a specific PR number
- `/loop 5m /babysit` — run a pass every 5 minutes (Boris's pattern)

## Step 1 — Identify the target PR

If a PR number was passed as an argument, use it. Otherwise resolve the PR for
the current branch (the branch named in this repo's development-branch rule).
If no open PR exists, report that and stop — do not open one.

Capture: PR number, head branch, base branch, mergeable state, CI status,
and the list of unresolved review threads.

## Step 2 — Triage (in priority order)

Take **one** corrective action per run, highest priority first. This keeps each
loop pass small, reviewable, and cheap.

1. **Failing CI** → fetch the failing job logs, diagnose the root cause, apply
   the minimal fix, push. If a `pr-address` or `pr-review` skill is available
   in this repo, invoke it for the diagnosis. Do not disable tests to go green.
2. **Merge conflict / behind base** → rebase the head branch onto the base,
   resolve conflicts conservatively (preserve both sides' intent), and push.
3. **Unresolved review comments** → for each actionable comment, apply the
   change and reply only where a reply adds information (e.g. why a suggestion
   was not taken). Resolve threads you've addressed.
4. **All green, no open comments** → report ready-to-merge. Do not merge unless
   the loop's instructions or this repo's PR workflow explicitly authorize it.

## Step 3 — Guardrails

- **Stay on the designated branch.** Never push to a different branch.
- **One logical change per push.** Don't bundle a CI fix with comment replies.
- **Ambiguous fix → ask, don't guess.** If a review comment has multiple valid
  interpretations or the change is architecturally significant, surface the
  question instead of pushing a speculative fix.
- **Respect the repo's hard rules** (CLAUDE.md): privacy/UID and units rules,
  secrets handling, and any human-review gate. A babysit pass never bypasses a
  human-review requirement.
- **Verify before reporting green.** A passing local build is not proof CI
  passes — read the actual CI result.

## Step 4 — Report

End each pass with a short status line, not a narration of every step:

```
PR #<n> · <state>  (CI: <pass/fail> · conflicts: <y/n> · open comments: <count>)
Action this pass: <what changed, or "none — waiting on CI / human review">
```

Stay silent on no-op passes (nothing changed, nothing to say) to avoid noise.
Stop the loop when the PR is **merged** or **closed**.

## Notes

This command is the unit of work; `/loop` is the scheduler. To run it
unattended locally: `/loop 5m /babysit`. In a remote/web session, the
event-driven equivalent is subscribing to the PR's activity so CI and review
events wake the session instead of polling.
