# Followups: 002-setup-docs-fixes

- home-lab `ssh-setup`: when it re-pins the VPS host key (after a rebuild), it trusts whatever key answers (TOFU). Make it show the fingerprint, or check it against a value given out of band, before it writes `ssh_known_hosts`. (Review 1, security.)
