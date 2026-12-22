---
id: PB-21
title: Credential Dumping
owner: SOC Lead
audience: SOC analyst (L2/L3)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker harvests credentials from a system: LSASS memory, the SAM or NTDS.dit database, cached tickets, or stored secrets, which lets them move laterally and escalate.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-21 |
| **Default severity** | High; Critical when domain credentials (NTDS.dit) or many accounts are taken |
| **Escalate to Critical when** | The domain credential store (NTDS.dit) is accessed, or domain admin credentials are dumped |
| **MITRE ATT&CK** | T1003 OS Credential Dumping, T1003.001 LSASS Memory, T1003.002 SAM, T1003.003 NTDS, T1558 Steal or Forge Kerberos Tickets, T1555 Credentials from Password Stores |
| **Typical alerts** | LSASS access by a non-system process, a copy of NTDS.dit or SAM, mimikatz or comsvcs.dll behaviour, DCSync from a non-DC, access to credential stores |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Credential dumping is how an attacker turns one compromised host into access to many: by stealing passwords, hashes or tickets from memory (LSASS), the local SAM, the domain database (NTDS.dit), or stored secrets. Once they have these, they can move laterally and escalate. Treat any confirmed credential dumping as a serious compromise: the stolen credentials must be considered lost and reset. Success for the defender: the dumping is caught, the exposed credentials are reset, and the attacker is cut off before using them widely.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| LSASS accessed by an unusual process | EDR, Sysmon 10 |
| A copy of NTDS.dit, SAM or SYSTEM | EDR, file events |
| DCSync (replication) from a non-DC | Windows 4662, EDR |
| Known credential-theft tool behaviour (mimikatz, comsvcs) | EDR |
| Access to password stores and vaults | EDR, file events |

**False positives:** legitimate backup of NTDS.dit by a DC, security tooling that reads LSASS, an admin tool.

## 3. Triage (first 15 to 30 minutes)

- [ ] What was dumped: LSASS (this host), SAM (local accounts), NTDS.dit (the whole domain), tickets, stores?
- [ ] Which host and account did it?
- [ ] How privileged is the access? NTDS.dit means the whole domain.
- [ ] Is this part of a larger intrusion?

Decision: any confirmed dumping, High; NTDS.dit or domain admin credentials, Critical, open the war room (SOP-42).

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Which credentials are exposed? | What was dumped and which accounts it contains |
| How did they get the access to dump? | Trace the foothold and escalation |
| Have the stolen credentials been used? | Logons with those accounts from new sources after the dump |
| Persistence? | New accounts, keys, tasks |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the host | SOC, infra |
| Reset the exposed credentials; for NTDS.dit, plan a wide reset and KRBTGT twice | Identity team |
| Revoke sessions and tickets | Identity team |

> WARNING: Credentials that were dumped must be treated as stolen even if you see no use yet. Reset them. For NTDS.dit, assume the entire domain's credentials are exposed and plan a domain-wide reset with the identity team.

## 6. Eradication and recovery

- [ ] Rebuild the host; remove attacker persistence.
- [ ] Reset the exposed credentials and, for domain exposure, the KRBTGT account twice.
- [ ] Protect LSASS (Credential Guard), restrict who can access DCs and credential stores.
- [ ] Monitor for 30 days for use of the exposed accounts.

## 7. Communication

SOC lead and identity team at once; CISO and the war room for domain-level exposure. Use out-of-band channels if domain admin is compromised.

## 8. Evidence to keep

The dumping event, the tool or method evidence, the host timeline, and the list of exposed accounts reset.

## 9. Lessons learned

How did the attacker get the access to dump credentials? Is LSASS protected and DC access restricted? Detections to add: LSASS access, NTDS.dit and SAM copy, DCSync from non-DC.
