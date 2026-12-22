---
id: PB-43
title: SaaS Application Compromise
owner: SOC Lead
audience: SOC analyst (L2), identity and SaaS admins
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a software-as-a-service (SaaS) application holding your data is compromised: an account takeover, an admin breach, or data abuse inside the app, where your data lives outside your network.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-43 |
| **Default severity** | High; Critical for a SaaS admin compromise or mass data access |
| **Escalate to Critical when** | A SaaS admin account is taken over, or large amounts of data are accessed or exfiltrated |
| **MITRE ATT&CK** | T1078.004 Cloud Accounts, T1530 Data from Cloud Storage, T1114 Email Collection, T1567 Exfiltration Over Web Service, T1098 Account Manipulation |
| **Typical alerts** | Risky sign-in to a SaaS app, mass download or external sharing, an admin change, a new OAuth app, data abuse inside a SaaS app (CRM, file storage, collaboration) |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Your data increasingly lives in SaaS apps (email, file storage, CRM, HR, collaboration), outside your network and with their own settings and logs. A SaaS compromise, through account takeover, an admin breach, or abuse of connected apps, can expose a lot of data without touching your endpoints. Success for the defender: the compromised account or app is contained, what data was accessed or shared is scoped, and the SaaS configuration is hardened. See also SOP-57.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Risky sign-in to a SaaS app | SaaS and IdP sign-in logs |
| Mass download or external sharing | SaaS audit logs |
| An admin change or new admin | SaaS audit logs |
| A new OAuth app or integration | SaaS and IdP logs |
| Data abuse inside the app | SaaS audit logs |

## 3. Triage (first 15 to 30 minutes)

- [ ] Which app and account, and is the account an admin?
- [ ] What happened: a takeover, an admin change, mass data access, external sharing?
- [ ] Is it a real compromise or benign unusual use?
- [ ] What data does the app and account hold?

Decision: account compromise, High; SaaS admin takeover or mass data access, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| How was it compromised? | Sign-in logs: phished credentials, token theft, OAuth consent |
| What was accessed or shared? | SaaS audit logs: downloads, shares, exports |
| Admin or config changes? | SaaS admin audit: new admins, settings weakened, forwarding |
| Other accounts or apps involved? | The same source, OAuth apps, admin actions |

## 5. Containment

| Action | Owner |
|:---|:---|
| Reset the account, revoke sessions and tokens (PB-03) | Identity team |
| Remove attacker persistence: OAuth consents, forwarding, admin grants | SaaS admin |
| Revoke external shares the attacker created | SaaS admin |
| Reverse malicious config or admin changes | SaaS admin |

## 6. Eradication and recovery

- [ ] Remove all attacker persistence and confirm the account and app are clean.
- [ ] Enforce phishing-resistant MFA and conditional access for the SaaS app.
- [ ] Tighten SaaS configuration: sharing, admin roles, OAuth app approval (SOP-57).
- [ ] Assess and, if needed, report data exposure.
- [ ] Monitor the app and account for 30 days.

## 7. Communication

SOC lead and SaaS admin; CISO for an admin compromise or mass data access; legal and privacy for data exposure.

## 8. Evidence to keep

The SaaS sign-in and audit logs, what was accessed and shared, the config or admin changes, and the persistence removed.

## 9. Lessons learned

Was the SaaS app protected with strong MFA and good configuration? Were OAuth apps controlled? Detections to add: risky SaaS sign-ins, mass download and sharing, admin changes, new OAuth apps.
