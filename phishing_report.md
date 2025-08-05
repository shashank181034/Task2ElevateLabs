# 🛡️ Phishing Email Report: Suspicious Message from Eraser.io

## 📅 Date of Report
**August 5, 2025**

## 📧 Summary
This report documents the results of an email header analysis for a potentially suspicious message received from **Eraser <shin@eraser.io>**. The email was found in the **Spam** folder and analyzed using MxToolbox Email Header Analyzer (https://mxtoolbox.com/EmailHeaders.aspx).

---

## 🔍 Delivery Analysis

| Field                | Status              | Notes                                                  |
|----------------------|---------------------|--------------------------------------------------------|
| **SPF Authenticated**| ✅ Pass            | Sender's IP is authorized via SPF                      |
| **SPF Alignment**    | ✅ Pass            | SPF domain matches the "From" address                  |
| **DKIM Authenticated**| ❌ Failed for eraser.io | DKIM signature not verified (possible spoofing)  |
| **DKIM Alignment**   | ✅ Pass            | Matches domain, but one DKIM check failed              |
| **DMARC Compliant**  | ❌ Problem         | DMARC policy is `p=none`, no enforcement               |

---

## 📨 Mail Path (Relay Information)

| Hop | From (Domain/IP)                   | To                | Time (UTC)              | Blacklist Status    |
|-----|------------------------------------|-------------------|-------------------------|---------------------|
| 1   | hl.d.sender-sib.com (77.32.148.38) | mx.google.com     | 2025-07-28 13:55:46 UTC | Not Blacklisted     |
| 2   | (IPv6: 2002:a05:6a20:7350...)      |                   | 2025-07-28 13:55:46 UTC | N/A                 |

---

## 🧪 SPF, DKIM, and DMARC Details

### DMARC Policy
```txt
v=DMARC1; p=none; sp=none; aspf=s; adkim=s;
```
- **Policy:** None (monitoring only)
- **Risk:** Email can pass SPF/DKIM but still be spoofed.

### SPF Record
```txt
v=spf1 include:spf.brevo.com mx ~all
```
- **Status:** Pass
- **Includes:** Brevo (Sendinblue) mail services

### DKIM (Eraser.io)
- **Selector:** brevo2
- **Status:** ❌ Failed
- **Possible cause:** Message may be spoofed or signature invalid.

### DKIM (mailin.fr)
- **Selector:** mail
- **Status:** ✅ Passed

---

## ⚠️ Security Assessment

| Indicator               | Risk Level | Explanation                                                  |
|-------------------------|------------|--------------------------------------------------------------|
| **Spam Folder**         | 🔴 High    | Automatically flagged by Gmail                               |
| **DKIM Failure**        | 🔴 High    | Message could be spoofed if signature is invalid             |
| **DMARC Policy = none** | 🟠 Medium  | No enforcement, leaves room for spoofing                     |
| **SPF Pass**            | 🟢 Low     | Legitimate sender server, but not sufficient alone           |
| **Mailing Platform**    | 🟠 Medium  | Sent using Sendinblue (often used for bulk or marketing)     |

---

## 📌 Recommendations

- ✅ Do **not** click on any links or attachments in the email.
- ❌ Avoid replying or sharing personal information.
- 🧹 Mark the message as **Phishing** in your email client.
- 🛡️ Enable strict spam filtering and two-factor authentication.
- 📩 Report this to your email provider or IT admin if from a corporate device.

---

## 📁 Sample Headers (Redacted)

```txt
From: Eraser <shin@eraser.io>
Return-Path: bounces-gxw04-shin=eraser.io@hl.d.sender-sib.com
Received: by mx.google.com from hl.d.sender-sib.com (77.32.148.38)
DKIM Signature: (FAIL for eraser.io, PASS for mailin.fr)
SPF: Pass
DMARC: Pass (Policy = none)
Message-ID: <202528071313.1tid7cex3k0jj@hl.d.sender-sib.com>
```

---

## 🧾 Conclusion

While the email appears to come from a legitimate source and passes SPF, the **failed DKIM authentication for `eraser.io`**, combined with **no DMARC enforcement** and the message being sent via a bulk service (Sendinblue), raise **significant phishing and spoofing concerns**.

Always treat such emails with caution.

---

## 🛠 Tools Used
- MxToolbox Email Header Analyzer  
- Gmail Header Viewer  
- Manual Review  

---

## 👤 Reported by
**Shashank Midasala** 