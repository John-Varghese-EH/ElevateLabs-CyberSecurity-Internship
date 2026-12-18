# Task 5: Network Traffic Capture and Analysis

Captured live network packets on `wlan0` using `tshark`/Wireshark, filtered and inspected the traffic by protocol, and exported the session as a `.pcap` file.

![Wireshark filtered capture](wireshark_capture.jpg)

*(Note: Hardware MAC addresses in `wireshark_capture.jpg` and the local `172.25.x.x/21` IP in notes were masked for privacy.)*

## Capture Setup

- **Tools:** Wireshark / `tshark`
- **Interface:** `wlan0` (`172.25.x.x/21`, local IP masked in notes for privacy)
- **Capture Filter:** `port 53 or icmp or port 80 or port 443`
- **Traffic Generated:** ICMP echo (`ping -c 3 1.1.1.1`) and HTTP request (`curl -sI http://example.com`)

## Protocols Observed (245 Frames, 78,051 Bytes)

| Protocol | Frames | Bytes | Observed Activity |
| :--- | :--- | :--- | :--- |
| `TCP` | 127 | 32,448 | Handshakes, ACKs, TLS (`65` frames), and HTTP (`2` frames) |
| `UDP` | 112 | 45,015 | QUIC (`44` frames) and UDP/443 datagrams |
| `TLS` | 65 | 27,945 | Encrypted HTTPS application data over `443/tcp` |
| `QUIC` | 44 | 26,261 | Encrypted HTTP/3 transport over `443/udp` |
| `ICMP` | 6 | 588 | 3 echo requests and 3 echo replies to `1.1.1.1` |
| `HTTP` | 2 | 527 | Plaintext `HEAD / HTTP/1.1` and `HTTP/1.1 200 OK` |

## Display Filters Tested in Wireshark

- `icmp` (shows the 6 ping request/reply frames)
- `http` (shows the `HEAD /` request and `200 OK` response)
- `tls` (shows encrypted TCP/443 sessions)
- `quic` (shows encrypted UDP/443 sessions)

## Files

- [wireshark_capture.jpg](wireshark_capture.jpg): Wireshark screenshot showing `icmp || http` display filter
- [capture.pcap](capture.pcap): Exported packet capture (`245` frames)
- [packet_analysis_report.md](packet_analysis_report.md): Detailed protocol breakdown and packet-level findings
