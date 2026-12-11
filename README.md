# Task 2: Analyze a Phishing Email Sample

**Cyber Security Internship, Elevate Labs**

## Objective
Identify phishing characteristics in a suspicious email sample.

## Sample analysed
A fake **PayPal "Suspicious Activity"** email (screenshot in `screenshots/phishing_email_sample.png`).

## What I did
1. Obtained a sample phishing email (PayPal impersonation).
2. Examined the sender address for spoofing (`paypal@securessoft.com` vs the real `paypal.com`).
3. Reviewed what must be checked in the headers (SPF, DKIM, DMARC, Return-Path, Reply-To) using a free header analyzer.
4. Identified the suspicious call-to-action button and links.
5. Looked for urgent or threatening language and requests for sensitive data.
6. Checked spelling, grammar and layout problems.
7. Summarised all phishing traits in a detailed report.

## Files
| File | Description |
|---|---|
| `phishing_email.txt` | Text version of the email sample |
| `phishing_email_detailed_report.md` | Detailed report: findings, IOCs, actions, prevention tips |
| `screenshots/phishing_email_sample.png` | Screenshot of the analysed email |

## Tools used
- Email screenshot / text viewer
- MxToolbox Email Header Analyzer (free)

## Key findings
- Sender domain `securessoft.com` does not match PayPal
- Fear tactic: "suspicious activity on your credit card"
- Requests identity documents by email
- Generic **VERIFY NOW** button hiding the real link
- No personalised details, vague and awkward wording, poor layout

## Outcome
Awareness of phishing tactics and email threat analysis skills.
