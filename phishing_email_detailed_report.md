# Phishing Email Detailed Analysis Report

| | |
|---|---|
| **Task** | Cyber Security Internship, Task 2: Analyze a Phishing Email Sample |
| **Analyst** | R. Divya |
| **Sample** | PayPal "Suspicious Activity" phishing email (`screenshots/phishing_email_sample.png`) |
| **Text version** | `phishing_email.txt` |
| **Tools used** | Email screenshot review, MxToolbox Email Header Analyzer (free) for header checks |
| **Final verdict** | **PHISHING, high confidence** |

![Phishing email sample](screenshots/phishing_email_sample.png)

---

## 1. Introduction
Phishing is a social-engineering attack in which an attacker impersonates a trusted organisation to steal
credentials, card details or personal documents, or to deliver malware. This report examines a fake
PayPal email that claims "suspicious activity" on the user's credit card and pushes the user to click
**VERIFY NOW**.

## 2. Email Overview

| Field | Value |
|---|---|
| Subject | PayPal Suspicious Activity |
| Display name | PayPal |
| Sender address | `paypal@securessoft.com` |
| Recipient | alex.morgan@yourcompany.com |
| Header banner | PayPal logo + "Service Center" |
| Call to action | **VERIFY NOW** button |
| Footer links | Community, FAQ, Support, Resource site |

## 3. Methodology
1. Examined the sender's email address for spoofing.
2. Read the email body for urgent or threatening language and requests for sensitive data.
3. Inspected the call-to-action button and links (hover to see the real URL).
4. Checked greeting, wording, grammar and layout quality.
5. Reviewed what header checks must be done (SPF, DKIM, DMARC, Return-Path, Reply-To).
6. Summarised all phishing traits.

---

## 4. Detailed Findings

### 4.1 Spoofed / fake sender address (marker 1 in the image)
- The display name says **PayPal**, but the real address is `paypal@securessoft.com`.
- PayPal emails come from the `paypal.com` domain. `securessoft.com` is an unrelated domain that only *contains* the word "paypal" in the username part.
- Attackers rely on people reading the display name and ignoring the domain.
- **Conclusion:** sender domain does not match the claimed organisation.

### 4.2 Fear and urgency in the message (markers 2 and 4)
- "We have found **suspicious activity** on the credit card linked to your PayPal account."
- "You must confirm your identity..."
- "We've also imposed **temporary limits** on certain features on your PayPal account."
- The email creates worry about money and account access so the victim reacts quickly without checking.

### 4.3 Request for sensitive information (marker 4)
- "Please **provide documents confirming your identity**."
- Real companies do not ask you to send identity documents by replying to or clicking an email.
- Goal: collect ID documents and card or login details for identity theft or fraud.

### 4.4 Vague and generic content
- No personal greeting and no name; it relies on a generic template.
- No specific details such as transaction amount, date, merchant or last 4 digits of the card.
- "You were recently asked to take an action... we didn't receive a requested response" is vague and does not say what action was requested.
- Real alerts give concrete details.

### 4.5 Suspicious call-to-action button (marker 5)
- The **VERIFY NOW** button has generic text, so the destination cannot be judged from the label.
- Hovering must show the real URL. In phishing emails it normally leads to a fake PayPal login page on a look-alike domain.
- Legitimate PayPal advice is to log in by typing `paypal.com` yourself, not through an email button.

### 4.6 Poor layout and language quality
- Body text is clipped at the left edge and the button text looks cut off ("VERIFY NOW" starts with a clipped letter).
- Awkward repeated wording: "confirm your identity to confirm that you are the owner."
- Unprofessional formatting is common when attackers copy a brand template.

### 4.7 Fake branding and generic footer
- Uses the PayPal logo with the title "Service Center" to look official.
- Footer links (Community, FAQ, Support, Resource site) are decoration. The link targets must be hovered; they may all point to the attacker's site or be non-functional.
- "Resource site" is not a typical PayPal footer item.

### 4.8 Header analysis (technical checks)
The screenshot shows only the visible message, not the raw headers, so the following checks must be done on
the original email using **Show original** and the **MxToolbox Email Header Analyzer**.

| Header check | What to look for | Expected result for phishing |
|---|---|---|
| `From` vs `Return-Path` | Do they use the same legitimate domain? | Different, unrelated domain |
| `Reply-To` | Different from `From`? | Often points to a third domain |
| `Received` chain | First hop and originating IP | Server not owned by PayPal |
| SPF | Is the sending IP authorised for the domain? | Fail / softfail for paypal.com |
| DKIM | Valid signature from paypal.com? | None or fail |
| DMARC | Alignment with the From domain | Fail |

> **Note:** SPF, DKIM and DMARC for this exact message are not visible in the screenshot, so no results
> are claimed here. Paste the real header results in the `screenshots/` folder if you have the original file.
> What is certain from the screenshot is that the **sender domain (`securessoft.com`) is not `paypal.com`**.

---

## 5. Indicator Summary

| # | Indicator | Where seen | Severity |
|---|---|---|---|
| 1 | Sender domain does not match PayPal (`securessoft.com`) | From field (marker 1) | High |
| 2 | Fear tactic: suspicious activity on credit card | Body (marker 2) | High |
| 3 | Urgency: account limits already imposed | Body (marker 2/4) | Medium |
| 4 | Asks for identity documents | Body (marker 4) | High |
| 5 | Generic "VERIFY NOW" button, destination hidden | Button (marker 5) | High |
| 6 | No personalisation or specific details | Whole email | Medium |
| 7 | Vague / awkward wording | Body | Low |
| 8 | Clipped text and poor layout | Whole email | Low |
| 9 | Fake branding, generic footer links | Header and footer | Medium |

## 6. Indicators of Compromise (from the visible content)
- Sender address: `paypal@securessoft[.]com`
- Sender domain: `securessoft[.]com`
- Subject: `PayPal Suspicious Activity`
- Call-to-action text: `VERIFY NOW`

## 7. Social Engineering Techniques Used

| Technique | How it appears |
|---|---|
| Authority / brand trust | PayPal logo, "Service Center" |
| Fear | Suspicious activity on your credit card |
| Urgency | Temporary limits already imposed |
| Pretexting | "You must confirm your identity" |
| Easy action | One big "VERIFY NOW" button |

## 8. Possible Impact
- Theft of PayPal login and card details
- Identity theft from submitted ID documents
- Unauthorised payments and account takeover
- Malware if the link leads to a malicious download

## 9. Recommended Actions
1. Do not click **VERIFY NOW** or any footer link and do not send any documents.
2. Do not reply.
3. Report it: forward to `phishing@paypal.com`, use *Report phishing* in your mail app, and in India report at https://cybercrime.gov.in.
4. Delete the email.
5. If you clicked or shared details: change your PayPal and email passwords, enable two-factor authentication, contact PayPal through the official site or app, and watch your card statements.

## 10. Prevention Tips
- Check the domain of the sender, not just the display name.
- Hover over links before clicking.
- Open the official site by typing the address yourself.
- Never send identity documents or card details by email.
- Enable 2FA and keep devices updated.

---

## 11. Conclusion
The PayPal "Suspicious Activity" email is phishing. The sender domain `securessoft.com` does not belong
to PayPal, the message uses fear and a vague pretext, asks for identity documents, and pushes the user to
a generic **VERIFY NOW** button. Combining sender analysis, content analysis and header checks gives a reliable way to detect email threats. The right response is to report and delete the message
without interacting with it.
