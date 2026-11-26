# Packet capture & traffic checks (`tcpdump`)

Quick wire checks on Arch (`wlo1` + `CloudflareWARP`) comparing cleartext vs. encrypted traffic.

## What showed up in captures
- **DNS (UDP 53):** `A` and `AAAA` queries/replies visible; noticed unencrypted port-53 `AAAA` traffic going over `wlo1` to `192.168.1.1` alongside local loopback (`127.0.2.2`).
- **HTTP (port 80):** Plaintext headers and HTML body readable directly with `-A` (`neverssl.com`).
- **Port 443:** Saw UDP traffic (`QUIC`/HTTP/3) to `162.159.198.2:443` with unreadable payload bytes under `-A`, while IPs, ports, timing, and packet sizes (e.g. 1353-byte packet) remained visible.
