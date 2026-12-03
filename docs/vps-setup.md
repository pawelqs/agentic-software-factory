# Factory VPS: checklist

OVH VPS-1 (BHS), Debian 13. [`harden.sh`](../scripts/harden.sh) and [`setup-agent.sh`](../scripts/setup-agent.sh) do most of the work. This file lists the steps the scripts can't do, in order.

**Users:** `debian` (admin, sudo) and `factory` (agents, no sudo).
**Open to the internet:** only SSH on port 822 (`SSH_PORT` in `harden.sh`): key-only, rate-limited by ufw, fail2ban.
**Keys of `factory`:** `/etc/ssh/authorized_keys/factory` (root-owned, so agents can't add keys), rebuilt by every `harden.sh` run from `debian`'s keys plus `keys/ellie-factory.pub`. Manual edits there are overwritten: add or revoke keys in those sources, then run `harden.sh` again.

> **Rescue:** KVM console in the OVH panel (VPS → "KVM") or rescue mode. Find both before you start.

## 0. OVH panel

- [ ] Enable **automatic renewal** of the VPS. An expired service is suspended (VPS stopped, API error `460 This service is expired`) and deleted after a few days; it looks like an outage.

## 1. Before hardening

- [ ] OVH panel: add your public key under *Account → SSH keys* (needed for rebuilds).
- [ ] From the laptop: `ssh-copy-id debian@<IP>`, then check that `ssh debian@<IP>` logs in with the key.
      Without it `harden.sh` stops, because disabling passwords would lock you out.

## 2. Hardening

On the VPS as `debian` (`ssh -t debian@<IP>`). The image may not ship git, so install it first:

```bash
sudo apt-get -o DPkg::Lock::Timeout=300 update && sudo apt-get install -y git
git clone https://github.com/pawelqs/agentic-software-factory
cd agentic-software-factory
sudo bash scripts/harden.sh
```

SSH moves from port 22 to 822. The current session stays open; new connections need the new port.

- [ ] The script reaches "Hardening done"; `ss -tulpn` shows nothing public except sshd on 822.
- [ ] **Keep this session open.** In a new terminal: `ssh -p 822 debian@<IP>` works with the key.
- [ ] If it prints "Reboot required": `sudo reboot`, then run it again (it should pass without changes).

## 3. Agent tools

In the same session, from the clone. The script is copied because `factory` may not be able to read `/home/debian`:

```bash
sudo install -o factory -g factory -m 755 scripts/setup-agent.sh /home/factory/
sudo -iu factory bash setup-agent.sh
```

- [ ] No `MISSING` in the checks (except maybe `herdr`).

## 4. Laptop

- [ ] `~/.ssh/config` (`IdentitiesOnly` stops the client from offering every agent key; failed offers count towards fail2ban bans):
  ```
  Host factory factory-admin
      HostName <IP>
      Port 822
      IdentityFile ~/.ssh/<your key>
      IdentitiesOnly yes
  Host factory
      User factory
  Host factory-admin
      User debian
  ```
- [ ] `ssh factory-admin` and `ssh factory` work.
- [ ] Herdr (if installed): `herdr machine add factory`, then `herdr --remote factory`.

## 4a. Ellie (RPi)

Ellie logs in as `factory` through an ssh-agent on the RPi host, without access to the private key: [ellie-access.md](design-decisions/ellie-access.md).

aibox ssh config pitfalls (details in [ellie-access.md](design-decisions/ellie-access.md)): `IdentityAgent` must point at the socket in the mounted dir (currently `/home/node/.ssh-agent/agent.sock`), because Herdr overrides `SSH_AUTH_SOCK` in its panes; `ls` on that dir fails, but the socket works; mounted config files must not be group-writable (ssh refuses them); the pinned `known_hosts` is generated only while the VPS answers.

- [ ] RPi (home-lab): `Host factory` in the host's `~/.ssh/config`, then `just aibox ssh-setup` (key, agent + socket proxy, ssh config for aibox) and `just aibox deploy`.
- [ ] Public key committed as `keys/ellie-factory.pub` and merged into `main`, then on the VPS `git pull` and `sudo bash scripts/harden.sh` again.
      Until then `ssh factory` from aibox fails with `Permission denied (publickey)`.
- [ ] Check as `debian`: `sudo ssh-keygen -lf /etc/ssh/authorized_keys/factory` shows a line with the comment `ellie` (not `ellie@rpi`: `harden.sh` replaces the comment).
- [ ] In aibox: `ssh factory true` and `herdr machine add factory`.

## 5. Secrets (factory env on the VPS)

Both go to `~/.config/factory/env` (chmod 600, created by `setup-agent.sh`), which `~/.config/factory/shellrc` loads at the top of `.bashrc`.
Format: one `KEY=value` per line, no quotes, no repeated `KEY=` (a pasted `GH_TOKEN=GH_TOKEN=ghp_…` gives `401 Bad credentials`).

To set a secret without an editor, history or argv, run on the laptop (it only accepts a token with the right prefix, so it refuses an empty value, `KEY=KEY=…` and `<code>#<state>`; it does not create `env` if it is missing; when it refuses it prints `not saved`):

```bash
read -rs T && [[ $T == sk-ant-oat01-?* && $T =~ ^[A-Za-z0-9_-]+$ ]] && printf '\nCLAUDE_CODE_OAUTH_TOKEN=%s\n' "$T" | ssh factory 'f=~/.config/factory/env; [ -f "$f" ] && sed -i "/^CLAUDE_CODE_OAUTH_TOKEN=/d" "$f" && cat >> "$f" && sed -i "/^$/d" "$f"' || echo 'not saved' >&2; unset T
```

```bash
read -rs T && [[ $T == ghp_?* && $T =~ ^[A-Za-z0-9_-]+$ ]] && printf '\nGH_TOKEN=%s\n' "$T" | ssh factory 'f=~/.config/factory/env; [ -f "$f" ] && sed -i "/^GH_TOKEN=/d" "$f" && cat >> "$f" && sed -i "/^$/d" "$f"' || echo 'not saved' >&2; unset T
```

Each replaces an existing line with the same name. The leading newline in `printf` keeps the new line apart from a last line without a trailing newline; the final `sed` removes the empty lines.

- [ ] **Claude:** on the laptop `claude setup-token` → `CLAUDE_CODE_OAUTH_TOKEN=...` in `env`.
      The token is the `sk-ant-oat01-…` that `claude setup-token` prints at the very end, after you paste the browser code back into the terminal. The browser code (`<code>#<state>`) is not a token: it gives `401 Invalid bearer token`.
      The token lasts a year and only allows inference. If it leaks, revoke it and create a new one.
- [ ] **GitHub:** account `ellie-7894` → *Settings → Developer settings → Tokens (classic)*: new token "factory", scopes **`repo` + `workflow`**
      (`workflow` lets agents set up CI; no `delete_repo`, no `admin:*`), with an expiry date → `GH_TOKEN=...` in `env`.
      Fine-grained PATs don't work for a collaborator on someone else's personal repo, hence classic.
- [ ] Test: `ssh factory 'gh auth status && claude -p "say hi"'`.
- [ ] Commits are authored as `ellie-7894` (set by `setup-agent.sh`); push goes through `gh auth git-credential`.

## 6. Finally

- [ ] Snapshot in the OVH panel (only one is kept, ~1.30 PLN net/month).
- [ ] Idempotency test: `ssh -t factory-admin 'cd agentic-software-factory && git pull && sudo bash scripts/harden.sh'` and `ssh factory 'bash setup-agent.sh'` pass a second time without errors.

## 7. Running a task

`setup-agent.sh` clones this repo to `~/factory` and links `claude/` into `~/.claude` (update: `git -C ~/factory pull`).

- [ ] `ssh factory 'cd ~/projects && claude -p "List only the names of the custom subagent types available to you via the Agent tool, comma-separated."'` prints every role in `claude/agents/` (file names without `.md`).
      `claude agents` is not this check: it manages background sessions (`--json` prints active ones), so `[]` there is normal.
- [ ] In a Herdr pane on the VPS: `start-task <owner/repo> <name> <spec.md>` (gets the next free number, e.g. `007-<name>`). Run `start-task <owner/repo> <name>` to resume (e.g. after a usage-limit reset).

## Open

- How Herdr should start after a reboot (`systemd --user` unit?). The docs don't describe a unit; `loginctl enable-linger factory` is already set.
- OVH API rebuild (`POST /vps/{id}/rebuild`) + scripts as a single step.

## Done

| Step | Date | Notes |
|---|---|---|
| Before hardening | | |
| Hardening | | |
| Agent tools | | |
| Laptop | | |
| Secrets | | |
| Snapshot | | |
