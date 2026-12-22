---
id: PB-20
title: Privilege Escalation
owner: SOC Lead
audience: SOC analyst (L2/L3)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker gains higher privilege than they started with: a new admin right, an exploited service, a stolen token, or abuse of a misconfiguration, which turns a small foothold into a serious one.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-20 |
| **Default severity** | High; Critical when domain, cloud or system admin is reached |
| **Escalate to Critical when** | Domain admin, cloud root, or local system on a critical server is obtained |
| **MITRE ATT&CK** | T1068 Exploitation for Privilege Escalation, T1078 Valid Accounts, T1134 Access Token Manipulation, T1548 Abuse Elevation Control Mechanism, T1098 Account Manipulation |
| **Typical alerts** | A user gaining admin rights, a new admin account, SUID abuse on Linux, token manipulation, exploitation of a privilege-escalation vulnerability, a service account acting as admin |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Privilege escalation is how an attacker turns limited access into powerful access: gaining admin, root or system rights through an exploit, a misconfiguration, a stolen token, or added permissions. It is a key step before lateral movement and the objective. Success for the defender: the escalation is caught, the account and host are contained, and how they escalated is closed off.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| A user added to an admin group or granted admin rights | Windows 4728/4732, cloud IAM |
| A new admin or privileged account | 4720, cloud CreateUser plus policy |
| Linux SUID abuse or sudo misuse | auditd, auth logs |
| Access token manipulation | EDR, Sysmon |
| Exploitation of a known privilege-escalation CVE | EDR, patch and vuln data |
| A service account behaving as an interactive admin | Logon analytics |

**False positives:** an approved admin grant, a legitimate role change, an admin doing admin work.

## 3. Triage (first 15 to 30 minutes)

- [ ] What privilege was gained, and on what (host, domain, cloud)?
- [ ] By whom, and does it match an approved change?
- [ ] How was it gained: exploit, misconfiguration, added rights, stolen token?
- [ ] Is this part of a larger intrusion (foothold, lateral movement)?

Decision: unapproved escalation, High; domain, cloud or critical-system admin, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| How did they escalate? | The method: exploit, SUID, token, added rights, misconfiguration |
| What did they do with it? | Actions taken as the higher privilege |
| Where did the foothold come from? | Trace back to initial access |
| Is there persistence at the new level? | New accounts, keys, tasks, services |

## 5. Containment

| Action | Owner |
|:---|:---|
| Remove the gained privilege; disable and reset the account | Identity team |
| Isolate the affected host | SOC, infra |
| Remove attacker persistence at the new level | SOC |
| Close the method (patch the CVE, fix the misconfiguration) | Owners |

## 6. Eradication and recovery

- [ ] Rebuild a host where system or root was obtained.
- [ ] Reset credentials and secrets the escalated access could reach.
- [ ] Fix the escalation path: patch, remove the misconfiguration, tighten permissions.
- [ ] Monitor for 30 days.

## 7. Communication

SOC lead and the system owner; CISO for domain, cloud or critical-system escalation.

## 8. Evidence to keep

The escalation event, the method evidence, the actions taken as the higher privilege, and the host timeline.

## 9. Lessons learned

Why was the escalation path open (unpatched, misconfigured, over-permissioned)? Detections to add: admin grants, new privileged accounts, SUID and token abuse, privilege-escalation exploit behaviour.
