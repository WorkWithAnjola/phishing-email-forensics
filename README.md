# Phishing Email Forensics: Business Email Compromise Investigation

**Case File for: Brightleaf Consulting**
**Analyst: Anjola**

---

## Overview

This project simulates a real world phishing triage workflow: a fictional Business Email Compromise (BEC) attempt targeting Brightleaf Consulting's Finance Manager, analyzed the way a Tier 1 SOC analyst would actually work the case. It covers header analysis, SPF/DKIM/DMARC authentication checks, social engineering red flags, and a full write up with IOCs and remediation recommendations, not just "this looked suspicious."

---

## Scenario

Priya Nair, Finance Manager at Brightleaf Consulting, received an urgent email appearing to be from Dara Okafor, the company's Managing Director, requesting an immediate wire transfer to a new vendor. Priya flagged it as suspicious before acting and forwarded it to the SOC for review.

This is a textbook Business Email Compromise (BEC) attempt, one of the costliest categories of phishing because it targets people, not systems, and often skips malware entirely.

---

## The Email



I’m in back to back meetings all day and can’t get on a call. I need you
to process an urgent payment to one of our new vendors before end of day.
This is time sensitive and the vendor is threatening to delay our
contract if payment isn’t received today.

Wire details:
Bank: Union Trust International
Account Name: Vantage Supply Co
Account Number: 8834562190
Amount: $18,750

Please confirm once it’s sent. Don’t loop in finance yet, I want to keep
this quiet until the contract is signed.

Thanks,
Dara
Managing Director, Brightleaf Consulting


---

## Raw Email Headers

Return-Path: d.okafor.mgmt@outreachmail-service.net
Received: from mx1.outreachmail-service.net (198.51.100.44)
by mail.brightleafconsulting.com with ESMTP; Wed, 22 Jul 2026 09:14:01 +0100
From: “Dara Okafor” dara.okafor@brightleaf-consulting.co
Reply-To: d.okafor.mgmt@outreachmail-service.net
To: priya.nair@brightleafconsulting.com
Subject: URGENT: Wire Transfer Needed Before EOD
Authentication-Results: mail.brightleafconsulting.com;
spf=fail (sender IP is 198.51.100.44) smtp.mailfrom=outreachmail-service.net;
dkim=fail header.d=brightleaf-consulting.co;
dmarc=fail action=none header.from=brightleaf-consulting.co
Message-ID: a83nfk29-lka2@outreachmail-service.net


---

## Investigation Steps

### 1. Sender Domain Verification
The visible "From" name shows `dara.okafor@brightleaf-consulting.co`. Brightleaf's real domain, confirmed against the company's actual employee directory from the JML audit project, is `brightleafconsulting.com`. The attacker's domain is a lookalike: hyphenated, and using a `.co` TLD instead of `.com`. This is typosquatting, a domain deliberately registered to be mistaken for the real one at a glance.

### 2. Return-Path and Reply-To Mismatch
The `Return-Path` and `Reply-To` headers both point to `outreachmail-service.net`, a domain with no relation to Brightleaf at all. This is the actual mailbox that would receive any reply, regardless of what the visible "From" name shows. Legitimate internal email from Dara would have a Return-Path matching `brightleafconsulting.com`.

### 3. Authentication Results
The header block includes SPF, DKIM, and DMARC results, all three failed:
- **SPF fail**: the sending server (198.51.100.44) is not authorized to send mail on behalf of the claimed domain
- **DKIM fail**: no valid cryptographic signature ties the message to the claimed sending domain
- **DMARC fail**: since both SPF and DKIM failed, DMARC (which relies on at least one passing) also fails

In a properly configured environment, a DMARC policy set to `quarantine` or `reject` would have stopped this message from reaching Priya's inbox at all. This environment's policy is set to `none`, meaning it logs failures but takes no action, a real and common misconfiguration worth flagging as a finding.

### 4. Sending IP Reputation Check
`198.51.100.44` (a documented example range used for this case, standing in for a real IP lookup) would normally be checked against a threat intelligence source such as AbuseIPDB or VirusTotal to determine if it has prior reports of spam or phishing activity.

### 5. Content and Social Engineering Analysis
Independent of the technical headers, the email body itself contains classic BEC manipulation patterns:
- Urgency ("before EOD," "time sensitive")
- Isolation ("don't loop in finance yet")
- Authority impersonation (posing as the Managing Director)
- A request that bypasses normal financial controls (no PO number, no second approver, no prior vendor history)

### 6. Link and Attachment Check
This particular email contains no clickable links or attachments, the entire attack relies on social engineering and a spoofed identity rather than malware. This is worth noting explicitly, since it demonstrates that phishing triage isn't only about scanning for malicious URLs, verifying sender identity and authentication results matters just as much.

---

## Indicators of Compromise (IOCs)

| Type | Value |
|---|---|
| Spoofed sending domain | brightleaf-consulting.co |
| Actual Return-Path domain | outreachmail-service.net |
| Sending IP | 198.51.100.44 |
| Subject line pattern | "URGENT: Wire Transfer Needed Before EOD" |

---

## Verdict

**Confirmed phishing: Business Email Compromise (CEO Fraud).**

The combination of a lookalike domain, failed SPF/DKIM/DMARC authentication, a mismatched Return-Path, and classic urgency/isolation social engineering language leaves no reasonable doubt. No wire transfer should be processed, and Priya's decision to flag rather than act was correct.

---

## Recommendations

**Immediate:**
- Block the sending domain (`outreachmail-service.net`) and the spoofed lookalike domain (`brightleaf-consulting.co`) at the email gateway
- Notify all finance staff of the attempted fraud with the specific red flags used, so they recognize the pattern if a variant arrives

**Process level:**
- Update the organization's DMARC policy from `none` to `quarantine` or `reject`, so authentication failures are actually acted on rather than just logged
- Require a documented second approver for any wire transfer over a defined threshold, regardless of who requests it or how urgently
- Register common lookalike domain variants of the company's actual domain to prevent future typosquatting, or monitor for their registration
- Run periodic phishing awareness simulations for finance and executive staff specifically, since BEC attacks target people, not infrastructure
