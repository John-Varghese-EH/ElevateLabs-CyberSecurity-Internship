# Phishing Analysis Report

**Files:** `phishing_sample.jpg`, `phishing_sample.eml`  
**Subject:** `Action Required: Update Your Payment Method for ChatGPT Plus.`  
**To:** `JUCRA TECH SUPPORT <hello@jucra.com>`

## 1. Suspicious Button Link (`zpr.io`)

Hovering over the green `Update Payment Method` button points to `https://zpr.io/xPpVaQANTNuN` instead of an official `chatgpt.com`, `openai.com`, or Stripe billing URL. Attackers use URL shorteners like `zpr.io` to hide the real phishing domain from both users and basic mail filters.

## 2. Branded Layout and Decoy Support Address

The email copies ChatGPT's styling, OpenAI's office address (`3180 18th St, San Francisco, CA 94110`), footer links (`Terms`, `Privacy`, `OpenAI.com`), and even mentions `support@openai.com` in the body text. Putting a real support address in plain text makes the email look normal at a glance, while the actual button sends the user elsewhere.

## 3. Billing Scare Without Account Details

The subject starts with `Action Required:` and claims the ChatGPT Plus payment was declined, listing paid perks to push the reader into updating card details quickly. At the same time, it is addressed to a shared support mailbox (`hello@jucra.com`) and includes no customer name, invoice number, or last four digits of a card.

## 4. Header Check (`phishing_sample.eml`)

- **Mismatched domains:** `From` (`openai-billing-notice.invalid`), `Return-Path` (`mail-notify-relay.invalid`), and `Reply-To` (`account-verify-desk.invalid`) are three unrelated domains, none of them `openai.com`.
- **Failed authentication:** `Authentication-Results` shows `spf=fail`, `dkim=fail`, and `dmarc=fail (p=REJECT)` for the sending IP `198.51.100.73`.
- **Untrusted relay:** The `Received` chain originates from `smtp-out-19.mail-notify-relay.invalid`, not OpenAI's mail servers.

## What to Do

1. Do not click `Update Payment Method` or open `https://zpr.io/xPpVaQANTNuN`.
2. Check billing status directly at `https://chatgpt.com` in a new tab instead of using email links.
3. Report the email with its `.eml` headers to the security team and block the sending IP/domain and `zpr.io` link at the mail gateway.
