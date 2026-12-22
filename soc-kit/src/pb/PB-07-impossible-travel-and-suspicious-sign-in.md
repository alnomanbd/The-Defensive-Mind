---
id: PB-07
title: Impossible Travel and Suspicious Sign-in
owner: SOC Lead
audience: SOC analyst (L1/L2)
review: Every 12 months, and after every real incident that used this playbook
summary: How to triage a sign-in that looks wrong: two logins too far apart to be the same person, a login from a new country or hosting IP, or an anonymiser, and decide whether it is a real user or a takeover.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-07 |
| **Default severity** | Medium; High once malicious activity follows the sign-in |
| **Escalate to Critical when** | A privileged, finance or executive account, or attacker persistence is found |
| **MITRE ATT&CK** | T1078 Valid Accounts, T1078.004 Cloud Accounts, T1133 External Remote Services |
| **Typical alerts** | Impossible travel, sign-in from a new country, login from a hosting or anonymiser IP, risky sign-in from the identity provider |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A suspicious sign-in is often the first visible sign of account takeover, but it is also frequently benign (a VPN, travel, a new device). The job is to tell them apart fast and, when it is real, contain the account before damage. Success for the defender: real takeovers are caught at the sign-in, benign ones are closed with a note, and the account's later activity decides the verdict.

## 2. Triggers and detection

| Signal | Means | Log source |
|:---|:---|:---|
| Impossible travel | Two sign-ins too far apart for the time | IdP sign-in logs |
| New country or city | Possible takeover, or travel | Sign-in logs |
| Hosting, TOR or anonymiser IP | Attackers hide behind these | Sign-in logs, threat intel |
| New device or unfamiliar user agent | Possible takeover | Sign-in logs |
| Risky sign-in flagged by the IdP | The provider's own risk engine | IdP risk detections |

**False positives:** a corporate VPN exit in another country, genuine travel, a new work device, a mobile network changing IP.

## 3. Triage (first 15 minutes)

- [ ] Is the second location explained (VPN, travel, a known device)?
- [ ] Did the sign-in succeed, and was MFA used?
- [ ] Is the source a hosting, TOR or known-bad IP?
- [ ] Did anything happen after the sign-in (rules, downloads, app access)?
- [ ] Ask the user: was this you?

Decision: explained and no odd activity, close benign; unexplained with post-login activity or a bad source, treat as account compromise (PB-03).

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Real user or attacker? | Device, MFA method, the user's normal pattern, their confirmation |
| What did the session do? | Mailbox rules, OAuth consents, file/app access, further sign-ins |
| Other accounts from the same source? | Sign-in logs for the IP or ASN across users |

## 5. Containment

| Action | Owner |
|:---|:---|
| Reset password, revoke sessions and tokens | Identity team |
| Remove attacker persistence (MFA methods, OAuth apps, rules) | Identity team |
| Block the source IP or range | SOC |

## 6. Eradication and recovery

- [ ] Enforce phishing-resistant MFA and conditional access (block risky sign-ins, unfamiliar locations).
- [ ] Disable legacy authentication, which bypasses MFA.
- [ ] Monitor the account for 30 days.

## 7. Communication

Confirm with the user through a trusted channel. Escalate per severity; a privileged account goes to the CISO.

## 8. Evidence to keep

Sign-in logs for the account and the source IP, the device and MFA details, and any post-login activity.

## 9. Lessons learned

Was conditional access in place? Could this have been blocked automatically? Detections to add or tune: impossible travel precision, sign-in from hosting ranges, risky sign-in follow-through.
