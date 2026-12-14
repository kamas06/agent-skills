---
name: council
description: Cross-model review council. Use when the user says "council" or "council N" (for example "council 9"). Runs the same read-only review on several flagship models in parallel, fixes real findings, and repeats until every member is satisfied.
license: MIT (adapted from Theo Browne's tstack council skill, github.com/t3dotgg/tstack)
---

# Council

## Council config (edit this block)

| Member | Model ID (exact, from `/model`) | Reasoning effort |
| --- | --- | --- |
| Claude Opus 5.5 | `claude-opus-5.5` | high |
| GPT-6.1 Sol | `gpt-6.1-sol` | high |

- If the user names members in their message ("council with Opus and Gemini"),
  use those for this run instead.
- Target score: `N` from "council N", otherwise 9/10.
- Max rounds: 3 (5 for security, auth, permissions, data loss or concurrency, or
  if the user asks).

## Orchestrator (you, the main session)

You coordinate the work and fix the code. You are not a council member and you
never score your own work.

### 1. Prepare

- Address outstanding PR comments and fix known issues first. Skip fixes to
  code that is about to be replaced.
- Run `git status --short`. Keep unrelated changes out of scope, and stop and
  ask if they overlap.
- Find the base: `git fetch origin`, then `git merge-base HEAD origin/<base-branch>`.
  Use `HEAD` if the work is uncommitted only.
- Run the relevant checks (build, lint, tests) and record the results.

### 2. Start the council

Start one subagent per member in the same turn, so they run in parallel:

- **Copilot CLI:** call the task/subagent tool once per member, with `model` set
  to that member's model ID and reasoning effort set to its effort, if the tool
  takes an effort option.
- **VS Code:** call `runSubagent` once per member, with `model` set to that
  member's model ID.

Every member gets the same **delegate brief** (below), filled in. Do not show
one member another member's answer.

If a member's model can't be started (not enabled by policy, over the cost tier,
rate limited, unknown ID), say so in the thread and carry on with the others.
Never quietly swap in a different model.

### 3. Handle the round

- Check each finding against the code as results arrive. Do not edit files
  until every member has finished the round.
- **Agree:** make the smallest fix. Prefer deleting or narrowing code over
  adding helpers, caches or options. Prove it works.
- **Disagree:** note concrete evidence (`file:line`, a test, or output) to send
  back next round.
- **Nit or out of scope:** decline in one line and list it as a follow-up.
- Re-run the checks and `git diff --shortstat <base>`.
- Fight scope creep. Never add tests or helpers just to chase nits or a higher
  score. If review changes make the PR meaningfully bigger, stop and check with
  the user.

### 4. Follow-up rounds

Run another round only if a blocker or `should` is still open, a member is below
the target score, or behaviour code changed since the last review. Send each
member the original brief, what you fixed or disputed (with evidence), and the
diff since the last round. Ask them to check only open findings and changed code,
and to mark each earlier ID `resolved` or `still open: <reason>`.

Stop when every member is at the target score or approves, or when you're out of
rounds. Running out of rounds is not approval: summarise both sides in 2-3 lines
and let the user decide.

### 5. Report

Report the results in the thread. If a PR is open, edit the PR description (do
not post a comment) to put this section before the final attribution line:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus 5.5 | 7/10 | 9/10 |
| GPT-6.1 Sol | 8/10 | 10/10 |
```

Write `no score` if a member gave none. Never invent a score. Don't push during
the loop. Push afterwards only if the user asks.

Finish with: rounds run, models used, diff size before and after, what changed,
declined findings, and whether you pushed.

## Delegate brief (send to every member)

```
You are one member of a review council. Other members on other providers' models
get this same brief on their own, and you will not see their answers.

Review only. Do not edit, create or delete files, commit, push, comment on PRs,
or start subagents. Use the shell only for read-only commands (git diff, git log,
git status, gh pr view, running existing checks).

Repo: <absolute path>
Base: <sha> (diff with `git diff <base> [-- <paths>]`, plus untracked files in `git status --short`)
Intent: <1-2 sentences>
Out of scope: <scope>
Checks: <results; note any missing or already failing>
Round: <n>. <For round 2+: what was fixed or disputed, with evidence, and the earlier finding IDs.>

Read the surrounding code, not just the diff. Find real bugs, broken callers,
and mismatches with the intent. Skip style unless it hides a bug. Favour the
smallest change. Flag unneeded code, guards, or low-value or redundant tests,
and say whether to delete, trim or fold them. Do not deduct points or ask for
permanent tests on narrow fixes, UI polish or rare edge cases when proof is
provided. Only ask for a test if you name the realistic regression and why
existing checks miss it.

Severity: blocker (intent is broken), should (a real bug callers will hit),
nit (everything else).

Reply format:
MODEL: <the model you are running on>
VERDICT: APPROVE or CHANGES
SCORE: N/10, plus what would raise it
S1 [blocker|should|nit] <file>:<line> <issue>. Fix: <suggestion>
S2 ...
(Round 2+: list each earlier ID as resolved or still open: <reason>)
```

## Not code?

If the user runs "council" on a plan, design or decision instead of a diff,
use the same flow without git. Each member gives risks, where it disagrees, a
recommendation and one first step. Skip scores. Report where members agree,
where they clash, and your recommended path.
