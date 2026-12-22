---
id: PB-35
title: SIM Swap
owner: SOC Lead
audience: SOC analyst (L2), identity team
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker takes over a user's phone number (SIM swap) to intercept SMS codes and calls, bypassing SMS-based MFA and password resets, usually targeting executives and finance.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-35 |
| **Default severity** | High; Critical for an executive, finance or privileged target |
| **Escalate to Critical when** | The target is high-value and accounts were accessed, or payment fraud followed |
| **MITRE ATT&CK** | T1111 Multi-Factor Authentication Interception, T1451 SIM Card Swap, T1078 Valid Accounts |
| **Typical alerts** | A user reports losing mobile signal suddenly, SMS MFA codes not arriving, account access after an SMS reset, a login following a number-based recovery, an executive reporting odd account activity |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

In a SIM swap, the attacker convinces (or bribes) a mobile carrier to move the victim's phone number to a SIM they control. They then receive the victim's SMS codes and calls, letting them pass SMS-based MFA and complete phone-based password resets. The targets are usually high-value: executives, finance staff, crypto holders. Success for the defender: the account takeover is contained, the user is moved off SMS MFA, and the carrier issue is addressed.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| A user suddenly loses mobile signal | User report |
| SMS MFA codes stop arriving | User report, IdP |
| Account access via an SMS code or phone reset from a new place | Sign-in and recovery logs |
| An executive reporting unexpected account activity | Report |

## 3. Triage (first 15 to 30 minutes)

- [ ] Is the user's number affected (no signal, codes not arriving)?
- [ ] Was any account accessed using an SMS code or phone-based reset?
- [ ] Who is the target, and how valuable (executive, finance, admin)?
- [ ] What accounts rely on SMS for that number?

Decision: suspected SIM swap with account access, High; high-value target or fraud, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Which accounts were accessed via SMS or phone reset? | Sign-in and recovery logs around the swap |
| What did the attacker do? | Account activity, especially payment and data |
| Which accounts still rely on this number? | Account recovery and MFA settings |

## 5. Containment

| Action | Owner |
|:---|:---|
| Reset passwords, revoke sessions for the affected accounts | Identity team |
| Remove SMS as an MFA and recovery method for the user | Identity team |
| Have the user contact the carrier to restore and lock the number (port freeze, PIN) | User, IT support |
| For any fraud, follow business email compromise or fraud response | Finance |

## 6. Eradication and recovery

- [ ] Move the user (and all high-value users) to phishing-resistant MFA (hardware keys, passkeys), off SMS.
- [ ] Remove phone-number-based account recovery for sensitive accounts.
- [ ] Advise high-value staff to add carrier-level protections (port-out PIN).
- [ ] Monitor the user's accounts for 30 days.

## 7. Communication

The user and identity team at once; CISO for an executive or privileged target; finance for any fraud.

## 8. Evidence to keep

The timeline of the number loss and account access, the sign-in and recovery logs, and the carrier correspondence.

## 9. Lessons learned

Was SMS MFA in use for high-value accounts? Could it be removed? Detections to add: account access via SMS or phone reset for sensitive users, MFA method changes.
