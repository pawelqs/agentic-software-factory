# Followups: 002-setup-docs-fixes

- home-lab `ssh-setup`: when it re-pins the VPS host key (after a rebuild), it trusts whatever key answers (TOFU). Make it show the fingerprint, or check it against a value given out of band, before it writes `ssh_known_hosts`. (Review 1, security.)
- home-lab `ssh-setup`: pin only the ed25519 host key (`ssh-keyscan -t ed25519`), so that an RSA/ECDSA key from a MITM present during re-pinning cannot be pinned next to the real one. (Review 2, security.)
