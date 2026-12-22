---
id: PB-26
title: Rogue Admin and Unauthorised Account
owner: SOC Lead
audience: SOC analyst (L2/L3), identity team
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an unauthorised account appears or an admin acts outside their mandate: an attacker-created account for persistence, or a legitimate admin misusing access. Both need investigation, with care for the people side.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-26 |
| **Default severity** | High; Critical for a privileged account or confirmed malicious admin action |
| **Escalate to Critical when** | A new admin or privileged account is attacker-created, or an admin causes serious harm |
| **MITRE ATT&CK** | T1136 Create Account, T1098 Account Manipulation, T1078 Valid Accounts, T1548 Abuse Elevation Control Mechanism |
| **Typical alerts** | A new account, especially admin, created outside the normal process; an admin granting themselves rights; privileged action with no change ticket; a dormant account suddenly active |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

An unauthorised account can be an attacker's persistence (a backdoor account they created) or a rogue or compromised administrator acting outside their mandate. The SOC investigates which, with care, because one path involves a named employee and must follow the privacy and HR process. Success for the defender: the account or action is understood, contained, and handled correctly, whether it is an attacker backdoor or an insider matter.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| A new account, especially admin, outside the process | Windows 4720, cloud IAM, IdP |
| An admin granting themselves or others rights | 4728/4732, cloud policy changes |
| A privileged action with no change ticket | Admin audit logs vs change records |
| A dormant account suddenly active | Logon analytics |

**False positives:** an approved new hire or admin grant, legitimate break-glass use, an approved change.

## 3. Triage (first 15 to 30 minutes)

- [ ] Which account or action, and is it privileged?
- [ ] Does it match an approved change, hire or ticket?
- [ ] Attacker-created (persistence) or a legitimate admin acting?
- [ ] If an admin, could the account be compromised rather than the person rogue?

Decision: attacker-created account, treat as compromise persistence (contain, scope); legitimate admin acting outside mandate, follow the insider and HR process (GOV-10) with care.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Who created it or acted, and from where? | Audit logs, source host and IP |
| Is it an attacker or the real admin? | Whether the admin's account shows compromise signs; confirm with them appropriately |
| What has the account done? | Its activity since creation or since the action |
| Related persistence or intrusion? | Other accounts, keys, tasks |

## 5. Containment

| Action | Owner |
|:---|:---|
| Disable the unauthorised account; preserve it as evidence first | Identity team |
| For a compromised admin, reset and revoke sessions (PB-03) | Identity team |
| For a rogue employee, coordinate with HR and legal before acting | SOC manager, HR, legal |

> WARNING: If the account belongs to a real employee acting wrongly, do not treat it as a simple technical cleanup. Follow the insider and privacy process (GOV-10): HR and legal authorise, the case is restricted, and analysts collect facts only.

## 6. Eradication and recovery

- [ ] Remove attacker-created accounts and any related persistence.
- [ ] Tighten account-creation and privilege-grant controls (approval, separation of duties).
- [ ] Review all privileged accounts for others that should not exist.
- [ ] Monitor for 30 days.

## 7. Communication

SOC lead and identity team; CISO for a privileged account; HR and legal for a rogue employee, through the agreed channel only.

## 8. Evidence to keep

The account creation or action event, its activity, the source, and the approvals (or lack of them).

## 9. Lessons learned

How was an account created or privilege granted outside the process? Is there approval and separation of duties? Detections to add: new admin accounts, self-granted rights, privileged actions without a ticket, dormant accounts activating.
