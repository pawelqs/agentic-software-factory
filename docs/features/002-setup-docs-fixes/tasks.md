# 002-setup-docs-fixes

## Summary
Bring `docs/vps-setup.md`, `docs/design-decisions/ellie-access.md` and `scripts/harden.sh` in line with what actually worked during the first real VPS setup: correct agent check, secrets format, OVH auto-renewal, Ellie key/aibox notes, and en_US.UTF-8 locale generation.

## Artefacts
- Spec: spec.md · Followups: followups.md
- Plan and reviews: .agents/002-setup-docs-fixes/ (not committed)
- Acceptance tests commit: —
- PR: #6

## Status
- [x] Plan — review round 1/5 (approved, suggestions only)
- [x] Acceptance tests (test-first: no — grep/static checks from plan, not committed)
- [x] Subtasks
- [x] Code review — round 2/5 (no Blocking/Required in round 2)
- [x] External review suggestions (round 4) — implemented, reviewed, pushed to #6
- [x] Wrap-up: agent notes addressed, .agents/ cleaned
- [x] PR opened (#6)
- [x] S4 (requirement 7, added after PR) — implemented, reviewed, pushed to #6

## Subtasks
### S1 vps-setup.md (sections 0, 4a, 5, 7) — files: docs/vps-setup.md · depends on: —
- [x] implemented, tests green
- [x] review fixes (rounds 1–2)

### S2 ellie-access.md — files: docs/design-decisions/ellie-access.md · depends on: —
- [x] implemented, tests green
- [x] review fixes (rounds 1–2)

### S3 harden.sh locale — files: scripts/harden.sh · depends on: —
- [x] implemented, tests green
- [x] review fixes (rounds 1–2)

### S4 shell-command rule — files: claude/CLAUDE.md · depends on: —
- [x] implemented, checked
- [x] review fixes (round 3)

## Notes
- 2026-12-03: started.
- 2026-12-03: plan round 1 written; test-first no (docs + harden.sh not runnable). New section 0 "OVH panel" added since none exists. Locale step goes inside step_base to keep step numbering.
- 2026-12-03: plan review 1: no Blocking/Required, 4 Suggestions. Plan approved; implementers apply the suggestions (merged into main wording, runnable greps, no LOCALE constant, grep -x >/dev/null instead of grep -q).
- 2026-12-03: S1–S3 implemented in parallel; grep checks and bash -n pass (shellcheck not installed). Starting code review round 1.
- 2026-12-03: review round 1 triaged (.agents/.../triage-1.md): 1 Required accepted (S3 locale.gen append branch) + cheap Suggestions for S1, S2, S3; 1 rejected (shellcheck not run — nothing to change). Followup added: ssh-setup host-key fingerprint check (home-lab).
- 2026-12-03: round 1 fixes applied to S1–S3 (bash -n ok; locale.gen logic and secrets one-liner exercised on temp files). Starting review round 2.
- 2026-12-03: review round 2: 0 Blocking/Required from all reviewers. Triage-2 accepted 4 low-risk Suggestions (S1, S2, S3), rejected 1 (env no-trailing-newline guard), 1 followup. Applying without a further review round; code review complete.
- 2026-12-03: round 2 Suggestions applied (S1 one-liner prints 'not saved', 4a pitfalls as plain text; S2 compare all host key types; S3 grep -x >/dev/null). Wrap-up next.
- 2026-12-03: wrap-up: no open agent notes; out-of-scope items in followups.md; reviews/triages deleted (plan.md, process.md kept). No test suite in repo; bash -n on all scripts passes. Opening PR.
- 2026-12-03: PR #6 opened. User then approved requirement 7 (claude/CLAUDE.md rule on plain shell commands, after an approval prompt blocked this unattended run). Added to spec; S4 is a 2–3 line doc change, so no new plan round: one implementer, then one review round (correctness + design), push to #6, update PR body.
- 2026-12-03: S4 review round 3 (correctness + design): 0 Blocking/Required. Triage-3 accepted 2 wording Suggestions (rule first; name &&/; chains, bash -c, heredocs; use Write/Edit), rejected 1 (split into sub-list: exceeds 3 lines). Applied, pushed to #6, PR body updated.
- 2026-12-03: external review of #6 (user's agent): 0 Blocking/Required. User approved 5 Suggestions for this PR: (1) one-liner validates prefix per key (sk-ant-oat01- for CLAUDE_CODE_OAUTH_TOKEN, ghp_ for GH_TOKEN); (2) CLAUDE.md shell rule also forbids $(...), multi-line commit messages via file + git commit -F, scripts go to .agents/<slug>/ or session scratchpad; (3) one-liner: printf with leading newline + sed deletes empty lines (no nested-quote tricks) so env without trailing newline is safe; (4) concrete socket path example IdentityAgent /home/node/.ssh-agent/agent.sock, mounted dir not listable but socket works (ellie-access.md + vps-setup.md 4a); (5) section 5 heading reworded, e.g. "Secrets (factory env on the VPS)". Round 4: implementers S1 (1,3,4,5), S2 (4), S4 (2) in parallel; then review round 4 (all three reviewers), triage, push, PR body.
- 2026-12-03: round 4 implemented (aab200b; one-liner test script 17/17). Review round 4: 0 Blocking/Required. Triage-4 accepted 4 small Suggestions (S1: require chars after token prefix, pitfall line wording, socket path as "currently"; S2: same socket wording; S4: commit-message file goes to .agents/<slug>/ or scratchpad), rejected 2 (scratchpad test script coverage — not committed; drop heredoc-in-$(...) reason — user asked for it). Applying without a further round.
- 2026-12-03: triage-4 fixes applied; one-liner test script 19/19 (bare-prefix cases added). Pushed to #6, PR body updated.
