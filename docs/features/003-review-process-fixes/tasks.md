# 003-review-process-fixes

## Summary
Make the review process consistent: triage decides `now`/`followup` for each accepted Suggestion,
every review round runs all three reviewers, the coordinator stops after doc-only `now` fixes, and
subagent output paths are set by agent definitions, not by coordinator prompts. Changes are limited to `claude/`.

## Artefacts
- Spec: spec.md · Followups: followups.md
- Plan and reviews: .agents/003-review-process-fixes/ (not committed)
- Acceptance tests commit: —
- PR: —

## Status
- [x] Plan — review round 1/5 (0 Blocking, 0 Required, 3 Suggestions)
- [x] Acceptance tests (test-first: no) — no test-writer at all; plan checks C1–C8 are the test suite
- [x] Subtasks
- [ ] Code review — round 3/5
- [ ] Wrap-up: agent notes addressed, .agents/ cleaned
- [ ] PR opened

## Subtasks
### S1 Triage now/followup — files: claude/agents/triage.md · depends on: —
- [x] implemented, checks green
- [x] review fixes (round 1)

### S2 Coordinator rounds, stop rule, output paths — files: claude/agents/coordinator.md · depends on: —
- [x] implemented, checks green
- [x] review fixes (round 1)
- [x] review fixes (round 2)

## Notes
- 2026-12-03: started. Plan round 1 written; planner proposes no test-writer (no test suite), grep checks C1–C8 instead.
- 2026-12-03: Plan review 1 clean. Decisions on its Suggestions: (1) test-writer does not run at all (markdown-only, no suite); rerunning C1–C8 counts as the full test suite in step 8. (2) C2/C7 table commands mis-escape pipes; implementers run them as real shell pipelines. (3) C8's "+3 lines" limit is not in the spec; treat it as a guideline, not a pass/fail check.
- 2026-12-03: Review round 1: 0 Blocking/Required; triage accepted 3 `now` Suggestions (S1 x2, S2 x1), 1 followup (followups.md), 3 rejected. S1 fix changes agent behaviour (counts as code) → round 2 required.
- 2026-12-03: Review round 2: correctness/security clean; triage accepted 1 Required (S2: step 6 must rely on triage's code-or-scripts flag). Round 3 required.
