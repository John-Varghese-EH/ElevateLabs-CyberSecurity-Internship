# Task 1: Local Network Port Scan

Scanned my local host and virtual subnet with Nmap to see which TCP ports were open and what services were listening.

## Scope

- **Tools:** Nmap `7.993`, `xsltproc`
- **Interfaces checked (`ip -4 -brief addr`):**
  - `lo` (`127.0.0.1/8`)
  - `waydroid0` (`192.168.240.1/24`)
  - `wlan0` (`172.25.x.x/19`, IP masked for privacy; skipped because it is a shared Wi-Fi network)
- **Targets scanned:** `127.0.0.1` and `192.168.240.0/24`

## Commands

```bash
nmap -sT -T4 -oN scan_results.txt -oX scan_results.xml 127.0.0.1 192.168.240.0/24
xsltproc scan_results.xml -o scan_results.html
```

*(Note: `-sS` needs root privileges; running the same command with `sudo nmap -sS` performs a TCP SYN scan.)*

## Open Ports Found

257 IPs scanned, 3 hosts up (`2.86s` total):

| Host | Port | Service | Notes |
| :--- | :--- | :--- | :--- |
| `127.0.0.1` | `53/tcp` | `domain` (DNS) | Local DNS resolver. Fine on loopback. |
| `127.0.0.1` | `631/tcp` | `ipp` (CUPS) | Local print service. Keep bound to `127.0.0.1`. |
| `127.0.0.1` | `1080/tcp` | `socks` | Local SOCKS proxy. Should never be exposed on `wlan0`. |
| `127.0.0.1` | `3000/tcp` | `ppp` (dev server) | Local app/API server port. Keep bound to localhost. |
| `192.168.240.1` | `53/tcp` | `domain` (DNS) | DNS listener for the Waydroid bridge. |
| `192.168.240.1` | `3000/tcp` | `ppp` (dev server) | Listening on the bridge IP as well; bind to `127.0.0.1` if not needed by containers. |
| `192.168.240.112` | `5555/tcp` | `personal-agent` (ADB) | Android Debug Bridge over TCP for Waydroid. High risk if exposed outside the local bridge. |

## Fixes / Hardening

1. Bind local dev servers (`3000/tcp`) and proxies (`1080/tcp`) to `127.0.0.1` instead of `0.0.0.0`.
2. Block incoming traffic from `wlan0` to `53/tcp` and `5555/tcp` in `nftables`/`ufw`.
3. Disable `cups.service` (`631/tcp`) when printing is not needed.

## Files

- [scan_results.txt](scan_results.txt)
- [scan_results.xml](scan_results.xml)
- [scan_results.html](scan_results.html)
