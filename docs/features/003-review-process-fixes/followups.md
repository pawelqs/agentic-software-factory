# Followups: 003-review-process-fixes

## From review round 1
- `followups.md` edits can go uncommitted: if triage appends followups and step 6 then stops with no fixes (or step 7 adds followups), nothing in the coordinator flow commits the file before step 8 pushes. Add "commit" to step 7 of `claude/agents/coordinator.md`. Reason: pre-existing gap, not caused by this task's changes.

## From review round 3
- Rejected findings can be lost before the PR body is built. They live only in `.agents/<slug>/reviews/<n>-summary.md`. Step 7 of `claude/agents/coordinator.md` deletes review and triage files, and then step 8 copies "rejected and unresolved findings from triage" into the PR body. A coordinator that resumes from tasks.md after step 7 has nothing to copy them from. Fix: in step 7, collect the rejected findings (into tasks.md or `process.md`) before deleting, or build the PR-body list before the deletion. Reason: the gap predates this task, and req. 4 of this task forbids changing wrap-up.
