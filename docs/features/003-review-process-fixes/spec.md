# Review process fixes

Approved in chat, 2026-12-03.

## Context (what happened in task 002)
- `claude/agents/triage.md` says accepted Suggestions go to `followups.md`, but the coordinator applied "cheap" Suggestions directly, sometimes in scripts, without another review round.
- After a spec change mid-task, the coordinator ran round 3 with only `reviewer-correctness` and `reviewer-design`; security was skipped.
- Review file names drifted: the reviewer, plan-reviewer and triage definitions consistently use `.agents/<slug>/reviews/<n>-<kind>.md`, `reviews/plan-<n>.md` and `reviews/<n>-summary.md`, and `coordinator.md` names no paths. But in task 002 the coordinator wrote its own paths into subagent prompts (`.agents/<slug>/review-<n>-<kind>.md`, `triage-<n>.md`), and the subagents followed the prompt (see `process.md` of 002).
- Review and triage files must still be deleted at wrap-up: a list of unaddressed findings must never reach the repo. Do not change that.

## Goal
One consistent, written rule for what happens to each review finding, and full reviews every round.

## Requirements
1. `claude/agents/triage.md`: for every accepted Suggestion, triage decides `now` (within the task's scope and cheap) or `followup` (out of scope or large), with a one-line reason.
   - **Fixes** list: accepted Blocking, Required and `now` Suggestions, grouped by subtask, each marked with its severity.
   - `followup` Suggestions are appended to `docs/features/<slug>/followups.md`.
   - **Rejected**: finding and reason (summary file only; the coordinator copies them to the PR body as today).
   - Reply also says whether any fix changes code or scripts (not only docs/wording).
2. `claude/agents/coordinator.md`, flow steps 5–6:
   - Every review round runs all three reviewers (`reviewer-correctness`, `reviewer-security`, `reviewer-design`) in parallel, then `triage`. No round with fewer reviewers, including rounds after a spec change.
   - After applying fixes, another round is required if the fixes included any Blocking or Required, or changed code or scripts. If they were only `now` Suggestions limited to docs or wording, the coordinator may stop without another round and notes this in `tasks.md`.
   - Round limit stays 5.
3. Output paths belong to the agent definitions. `coordinator.md` ("Subagent prompts" section) says not to give subagents output paths of their own; pass slug and round, and let each definition decide where it writes.
4. Wrap-up (step 7) still deletes review and triage files; keep `plan.md` and `process.md` until merge, as today.
5. Keep the definitions as short as possible; change only what these requirements need.

## Acceptance criteria
- `coordinator.md` tells the coordinator not to set subagent output paths; review paths in `claude/agents/` are unchanged.
- `triage.md` and `coordinator.md` describe the same handling of Suggestions (requirement 1–2); no remaining sentence says all accepted Suggestions go to `followups.md`.
- `coordinator.md` states that every round runs all three reviewers.

## Out of scope
Severity definitions in `review-format`, reviewer focus areas, PR body format, anything outside `claude/`.
