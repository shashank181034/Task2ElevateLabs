# Task 2: Phishing Email Analysis

## Objective
To analyze a suspicious email from the spam folder using an email header analyzer and identify potential phishing traits.

## Tools Used
- MxToolbox Email Header Analyzer
- Gmail spam folder
- Manual review

## Findings Summary
- ✅ SPF, DKIM (mailin.fr), and DMARC passed.
- ⚠️ DKIM for `eraser.io` not authenticated.
- ⚠️ Message sent via Sendinblue mass mailing platform.
- ⚠️ Mismatched sending subdomain (`hl.d.sender-sib.com` vs `eraser.io`).

## Conclusion
While the email is not an obvious phishing attack, it displays mass marketing traits and could be risky if links/attachments are malicious. Awareness of such indicators is crucial in email security.

> 🛡️ Do not click unknown links or download files unless verified.

