# Task 4: Firewall Setup and UFW Rules

Configured and tested basic inbound firewall rules on Linux using UFW (Uncomplicated Firewall).

## Current Host Configuration

- **Tool:** `ufw` (`/usr/bin/ufw`, backed by `iptables` / `nftables`)
- **Initial Config (`/etc/ufw/ufw.conf`):** `ENABLED=no`, `LOGLEVEL=low`
- **Existing Rules (`/etc/ufw/user.rules`):**
  - `5353/udp` (mDNS)
  - `7236:7250` TCP/UDP (Wi-Fi Display / Miracast)
  - `53` and `67` (local DNS and DHCP)
  - `tailscale0` interface allow rules + `47984..48010` (streaming over Tailscale)
  - `1714:1764` TCP/UDP (KDE Connect)
  - `8000/tcp` (local web/dev port)

## Commands Used

1. List current firewall status and rules:
   ```bash
   sudo ufw status verbose
   ```
2. Enable UFW and add a rule blocking inbound Telnet (`23/tcp`):
   ```bash
   sudo ufw enable
   sudo ufw deny in 23/tcp
   sudo ufw status numbered
   ```
3. Test the blocked port locally (times out / fails when blocked):
   ```bash
   timeout 2 bash -c "</dev/tcp/127.0.0.1/23"
   ```
4. Allow inbound SSH (`22/tcp`) and verify rule order:
   ```bash
   sudo ufw allow in 22/tcp
   sudo ufw status numbered
   ```
5. Remove the temporary Telnet test block rule to restore normal state:
   ```bash
   sudo ufw delete deny in 23/tcp
   ```

## How UFW Filters Traffic

UFW manages Linux Netfilter chains with a default policy of `deny` for incoming traffic and `allow` for outgoing traffic. Incoming packets are evaluated top-to-bottom against numbered user rules:
- Packets matching an `ALLOW` rule (such as `22/tcp` for SSH) are accepted, and stateful connection tracking (`conntrack`) permits return packets for established sessions.
- Packets matching a `DENY` rule (such as `23/tcp` for Telnet) or matching no allow rule are dropped silently, preventing exposure of cleartext or unneeded services.

## Files

- [ufw_status.txt](ufw_status.txt): Captured UFW command output showing the rule additions, port `23/tcp` block test, and cleanup.
- [ufw_rules.conf](ufw_rules.conf): Snapshot of the host's `/etc/ufw/user.rules` tuple rules.
