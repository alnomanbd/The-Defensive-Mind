---
id: PB-06
title: MFA Fatigue and MFA Bypass
owner: SOC Lead
audience: SOC analyst (L1/L2), identity team
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker who has a password tries to get past multi-factor authentication (MFA): push flooding (MFA fatigue), SIM-swap or SMS interception, or a proxy that steals the code in real time.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-06 |
| **Default severity** | Medium for a failed attempt; High once MFA is passed and the account is accessed |
| **Escalate to Critical when** | A privileged, finance or executive account is accessed, or the attacker reaches the identity provider |
| **MITRE ATT&CK** | T1621 Multi-Factor Authentication Request Generation, T1111 MFA Interception, T1078 Valid Accounts, T1556.006 MFA |
| **Typical alerts** | Many MFA push prompts then an approval, MFA approved from a new country, new MFA method registered, sign-in with a stolen session after MFA |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

The attacker already has the password; MFA is the last barrier. They try to get past it by **push fatigue** (sending prompt after prompt until the user taps approve), **interception** (SIM swap or SMS theft), or a **real-time proxy** (an adversary-in-the-middle page that relays the code and steals the session). Success for the defender: the attempt is caught before the account is used, the account is contained, and the stolen session is revoked.

## 2. Triggers and detection

| Signal | Means | Log source |
|:---|:---|:---|
| Many MFA prompts in a short window | Push fatigue in progress | IdP sign-in and MFA logs |
| An MFA approval after a burst of prompts | The user may have given in | IdP MFA logs |
| MFA approved from a new country or device | Possible interception or proxy | Sign-in logs |
| New MFA method registered | Attacker securing access | IdP audit logs |
| Session active without a fresh MFA, from a new place | Stolen session token (AiTM) | Sign-in and token logs |

**False positives:** a user genuinely retrying, a flaky network causing repeats, a real trip abroad.

## 3. Triage (first 15 minutes)

- [ ] Was MFA passed, or only attempted? Attempt only is lower severity.
- [ ] How many prompts, and did one get approved?
- [ ] Whose account? Admin, finance or executive raises severity.
- [ ] Any new MFA method registered, or a session from a new place?
- [ ] Ask the user directly (not via the suspect account): did you approve a prompt you did not start?

Decision: attempts only, no approval, contain and reset as a precaution; approved from a new place, or new MFA method, treat as account compromise (PB-03).

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Did the attacker get in? | Sign-in success after the MFA event, from where |
| How did they pass MFA? | Push approval, a new method, or a session with no fresh MFA (AiTM) |
| What did they do after? | Mailbox rules, OAuth consents, file and app access |
| How did they get the password? | Phishing, infostealer, leak (PB-01, PB-08, PB-05) |

## 5. Containment

| Action | Owner |
|:---|:---|
| Reset password, revoke all sessions and tokens | Identity team |
| Remove any MFA method the attacker added; re-enrol the user cleanly | Identity team |
| Block the source IPs | SOC |
| For SIM swap, work with the mobile carrier and move off SMS MFA | Identity team |

## 6. Eradication and recovery

- [ ] Move the user (and ideally all admins) to phishing-resistant MFA: hardware keys or passkeys.
- [ ] Turn off SMS MFA for privileged and remote access.
- [ ] Configure MFA to limit or number-match prompts, reducing fatigue attacks.
- [ ] Monitor the account for 30 days.

## 7. Communication

Tell the user what happened and what to do. Escalate to the SOC lead for any approved access, and the CISO for a privileged or executive account. See Escalation and Communication.

## 8. Evidence to keep

Sign-in and MFA logs for the attempt window, the approval event, any new MFA method, and the source IPs.

## 9. Lessons learned

Why was SMS or push MFA in use for this account? Should it be phishing-resistant? Was the password already stolen, and from where? Detections to add: push flooding, MFA approved from a new country, new MFA method on an admin.
