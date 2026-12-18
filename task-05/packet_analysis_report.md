# Packet Analysis Report

**Capture File:** `capture.pcap` (`245` frames, `78,051` bytes)  
**Interface:** `wlan0`

## 1. Protocol Hierarchy Summary

Running `Statistics -> Protocol Hierarchy` in Wireshark (`tshark -r capture.pcap -q -z io,phs`) shows all 245 frames are IPv4 over Ethernet:
- **TCP (`127` frames):** `65` TLS frames and `2` plaintext HTTP frames, plus TCP control/ACK segments.
- **UDP (`112` frames):** `44` QUIC frames and `68` raw UDP/443 datagrams.
- **ICMP (`6` frames):** `3` Echo requests and `3` Echo replies.

## 2. Packet-Level Observations

1. **ICMP (`icmp`):** Frames `22`, `23`, `27`, `32`, `56`, and `59` show 3 ICMP Echo requests (`ttl=64`) to `1.1.1.1` and 3 matching replies (`ttl=248`).
2. **HTTP (`http`):** Frames `64` and `67` show an unencrypted `HEAD / HTTP/1.1` request to `172.66.147.243` (`example.com`) and an `HTTP/1.1 200 OK` response. Everything in HTTP headers is readable in plaintext.
3. **TLS & QUIC (`tls`, `quic`):** Background HTTPS/HTTP3 sessions over port `443` (`tcp` and `udp`) show `Application Data` payloads that remain encrypted without session keys (`SSLKEYLOGFILE`).
4. **Local DNS Note:** No `UDP/53` DNS packets appeared on `wlan0` because local resolution on this host is handled by `systemd-resolved` (`127.0.0.53:53` on loopback) and cached entries.

## 3. Security Takeaways

- Plaintext protocols like HTTP (`80/tcp`) expose request paths and headers directly in packet captures, while TLS (`443/tcp`) and QUIC (`443/udp`) protect payload confidentiality.
- Capture filters (`port 53 or icmp or port 80 or port 443`) narrow down disk captures, while display filters (`icmp`, `http`, `tls`, `quic`) isolate individual flows during analysis.
