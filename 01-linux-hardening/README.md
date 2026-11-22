# Lab 01: Linux Host Security Audit & Hardening

## Environment
- OS: Arch Linux (fish shell)
- Scope: Local host exposure, active services, account/file permissions, firewall, and kernel network parameters

## Audit Findings
- **Listening Sockets:** Local DNS on loopback, CUPS on loopback, mDNS/LLMNR via systemd-resolve, and browser UDP sockets; no sshd listener active.
- **Active Services:** 17 running systemd services with no unexpected daemons.
- **Privileged Accounts & Files:** Only UID 0 is root; /etc/passwd is -rw-r--r-- and /etc/shadow is -rw------- owned by root.

## Hardening Applied
- **Firewall:** Enabled ufw with default deny incoming and allow outgoing.
- **Kernel:** Configured /etc/sysctl.d/99-hardening.conf and applied settings with sysctl --system.
