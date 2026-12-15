# Task 2: Phishing Email Analysis

Reviewed a ChatGPT Plus "payment declined" phishing email, exported it as `.eml`, and documented the red flags.

![Phishing email sample](phishing_sample.jpg)

## Quick Summary

| What I Checked | What I Found | Why It Is Suspicious |
| :--- | :--- | :--- |
| Button URL | `https://zpr.io/xPpVaQANTNuN` | Uses a `zpr.io` shortener instead of `openai.com` or `chatgpt.com` |
| Sender & Routing | `From: openai-billing-notice.invalid`, `Return-Path: mail-notify-relay.invalid`, `Reply-To: account-verify-desk.invalid` | Three different domains; none belong to OpenAI |
| Mail Auth | `spf=fail`, `dkim=fail`, `dmarc=fail (p=REJECT)` | Sending IP (`198.51.100.73`) failed all checks |
| Greeting & Context | Sent to `JUCRA TECH SUPPORT <hello@jucra.com>` | Generic support mailbox with no user name, invoice ID, or card digits |
| Decoy Details | Includes `support@openai.com` and OpenAI's SF address | Copies real footer info to look legit while the button goes to `zpr.io` |

## Files

- [phishing_sample.jpg](phishing_sample.jpg): Original email screenshot showing the hovered CTA link.
- [phishing_sample.eml](phishing_sample.eml): Exportable `.eml` sample with headers and HTML/plain-text body *(sending domains and relay IPs sanitized with `.invalid` / RFC-5737 addresses)*.
- [phishing_report.md](phishing_report.md): Full write-up of the indicators and cleanup steps.
