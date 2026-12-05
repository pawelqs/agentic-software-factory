# Setup docs fixes

Approved in chat, 2026-12-03. Lessons from the first real setup of the factory VPS and Ellie's access.

## Goal
`docs/` and `scripts/harden.sh` match what actually works, so the next setup (or a rebuild) does not repeat the same mistakes.

## Requirements
1. `docs/vps-setup.md`, section 7: `claude agents` manages background sessions (`--json` prints active sessions); it does not list agent definitions, so `[]` is normal. Replace that check with one that works, e.g.
   `ssh factory 'cd ~/projects && claude -p "List only the names of the custom subagent types available to you via the Agent tool, comma-separated."'`
   which must include every role from `claude/agents/`. Say in one line what `claude agents` is for.
2. `docs/vps-setup.md`, section 5 (secrets):
   - `CLAUDE_CODE_OAUTH_TOKEN` is the `sk-ant-oat01-…` token that `claude setup-token` prints at the very end, after you paste the browser code back into the terminal. The browser code (`<code>#<state>`) is not a token and gives `401 Invalid bearer token`.
   - Format of `env`: one `KEY=value` per line, no quotes, no repeated `KEY=` (a pasted `GH_TOKEN=GH_TOKEN=ghp_…` gives `401 Bad credentials`).
   - A way to set a secret without an editor, history or argv, run on the laptop:
     ``read -rs T && printf 'CLAUDE_CODE_OAUTH_TOKEN=%s\n' "$T" | ssh factory 'f=~/.config/factory/env; sed -i "/^CLAUDE_CODE_OAUTH_TOKEN=/d" "$f"; cat >> "$f"'; unset T``
3. `docs/vps-setup.md`, section 0 (OVH panel): enable **automatic renewal** of the VPS. An expired service is suspended (VPS stopped, API error `460 This service is expired`) and deleted after a few days; it looks like an outage.
4. `docs/vps-setup.md`, section 4a, and `docs/design-decisions/ellie-access.md`:
   - Ellie's key appears in `/etc/ssh/authorized_keys/factory` with the comment `ellie` (not `ellie@rpi`); give the check command (`sudo ssh-keygen -lf /etc/ssh/authorized_keys/factory`).
   - `harden.sh` must be re-run from an up-to-date `main` after the key is committed; until then the login fails with `Permission denied (publickey)`.
   - Herdr overrides `SSH_AUTH_SOCK` in its panes, so the generated aibox ssh config needs `IdentityAgent <socket in the mounted dir>`; the mounted config files must not be group-writable (ssh refuses them) and the pinned `known_hosts` can only be generated while the VPS answers.
5. `scripts/harden.sh`: logins from clients that forward `LC_*=en_US.UTF-8` (macOS, the aibox) print `setlocale` warnings and a cloud-init "invalid locale" banner. Generate the `en_US.UTF-8` locale (package `locales`, uncomment it in `/etc/locale.gen`, `locale-gen`), idempotently, in the existing style of the script. Do not install `locales-all`.
6. Keep the existing style: short, checklists, no new sections unless needed.
7. `claude/CLAUDE.md` (read by all factory agents): even in bypass-permissions mode Claude Code stops and asks a human to approve shell commands it cannot check, e.g. a `bash -c` script or heredoc that runs `rm`; this blocks unattended runs (it happened during this task). Add a short rule, 2–3 lines: prefer plain single commands; put multi-step shell or Python logic in a script file in the scratchpad and run that file; delete files with a separate plain `rm <path>`. (Added 2026-12-03, approved by the user.)

## Acceptance criteria
- No remaining instruction in `docs/` says `claude agents` lists the agents (except history in `docs/features/001-agent-setup/`, which stays unchanged).
- Each point of requirements 2–4 is findable in the named file.
- `claude/CLAUDE.md` contains the requirement 7 rule in 2–3 lines.
- `bash -n scripts/harden.sh` passes; `shellcheck scripts/harden.sh` reports nothing new if shellcheck is available.
- The locale step is idempotent: a second run changes nothing (verified by reading the code; agents have no sudo on the VPS, so `harden.sh` is not run).

## Out of scope
The home-lab repo (`ssh-setup` script), Tailscale, Herdr unit, running `harden.sh`.
