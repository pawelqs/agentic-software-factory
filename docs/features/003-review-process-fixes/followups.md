# Followups: 003-review-process-fixes

## From review round 1
- `followups.md` edits can go uncommitted: if triage appends followups and step 6 then stops with no fixes (or step 7 adds followups), nothing in the coordinator flow commits the file before step 8 pushes. Add "commit" to step 7 of `claude/agents/coordinator.md`. Reason: pre-existing gap, not caused by this task's changes.
