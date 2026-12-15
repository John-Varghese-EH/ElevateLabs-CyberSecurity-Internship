# Task 3: Local Vulnerability Scan

Scanned the local machine (`127.0.0.1` and `192.168.240.1`) for known CVEs and common web/service issues using Nmap's service version detection and `vuln` NSE scripts.

## Commands Used

```bash
nmap -sT -sV --script "vuln and not dos" --script-timeout 15s -T4 -oN vuln_scan.txt -oX vuln_scan.xml 127.0.0.1 192.168.240.1
xsltproc vuln_scan.xml -o vuln_scan.html
```

## Findings Summary

1 host up (`127.0.0.1`), 5 open TCP ports checked (`65.59s` total):

| Port | Service / Version | Key Findings | Severity |
| :--- | :--- | :--- | :--- |
| `631/tcp` | `ipp` (`CUPS 2.4`) | `CVE-2024-47850` (`7.5`), `CVE-2022-26691` (`7.2`) | High |
| `53/tcp` | `tcpwrapped` | No vulnerabilities reported | Info |
| `1080/tcp` | `socks4` | Proxy listener active on localhost | Low |
| `3000/tcp` | `http` (Node.js Express) | XSS and CSRF checks negative | Info |
| `8082/tcp` | `http` (Uvicorn) | XSS and CSRF checks negative | Info |

See [vulnerability_report.md](vulnerability_report.md) for CVE details, false-positive verification notes, and remediation steps.

## Files

- [vuln_scan.txt](vuln_scan.txt): Plain-text Nmap vulnerability scan output
- [vuln_scan.xml](vuln_scan.xml): XML scan output
- [vuln_scan.html](vuln_scan.html): HTML report generated via `xsltproc`
- [vulnerability_report.md](vulnerability_report.md): Findings and mitigation write-up
