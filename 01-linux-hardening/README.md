# Host baseline & hardening (Arch Linux)

Checked local host exposure and applied basic firewall and sysctl settings on Arch (fish).

## What I checked
- **Sockets:** DNS and CUPS on loopback, mDNS/LLMNR via systemd-resolve, browser UDP sockets; no `sshd` listening.
- **Services:** 17 active systemd services, nothing unexpected standing out.
- **Users & perms:** Only UID 0 is `root`; `/etc/passwd` is `-rw-r--r--` and `/etc/shadow` is `-rw-------` (root-owned).

## Changes applied
- **Firewall:** Turned on `ufw` (default deny incoming, allow outgoing).
- **Kernel:** Wrote `/etc/sysctl.d/99-hardening.conf` and ran `sysctl --system`.
