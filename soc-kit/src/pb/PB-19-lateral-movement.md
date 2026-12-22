---
id: PB-19
title: Lateral Movement
owner: SOC Lead
audience: SOC analyst (L2/L3)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker who has a foothold moves from one host or account to others, using valid credentials, remote services and admin tools, before they reach the crown jewels.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-19 |
| **Default severity** | High; Critical when it reaches servers, domain controllers or crown jewels |
| **Escalate to Critical when** | Domain admin, a critical server, or crown-jewel data is reached |
| **MITRE ATT&CK** | T1021 Remote Services, T1021.001 RDP, T1021.002 SMB/Admin Shares, T1570 Lateral Tool Transfer, T1550 Use Alternate Authentication Material, T1078 Valid Accounts |
| **Typical alerts** | A logon from one internal host to many others, PsExec or WMI remote execution, use of admin shares, pass-the-hash or pass-the-ticket detections, an account used on hosts it never touches |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Lateral movement is how a single compromised host or account becomes a full intrusion: the attacker spreads using valid credentials, remote execution (PsExec, WMI, WinRM, SSH, RDP) and stolen authentication material. Catching it early, before they reach domain admin or the crown jewels, is one of the highest-value things a SOC does. Success for the defender: the spread is mapped and stopped, every reached host and account is contained, and the attacker is cut off before the objective.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| One internal host logging on to many others (4624 type 3/10) | Windows security, EDR |
| Remote execution: PsExec, WMI, WinRM, `sc create` on remote hosts | EDR, Sysmon, 7045 |
| Admin share use (C$, ADMIN$) | Windows, EDR |
| Pass-the-hash or pass-the-ticket | EDR, Kerberos logs (4768/4769) |
| An account used on hosts outside its normal pattern | Sign-in and logon analytics |

**False positives:** admins doing legitimate remote work, patch and software deployment tools, vulnerability scanners.

## 3. Triage (first 15 to 30 minutes)

- [ ] Which source host or account is doing the spreading?
- [ ] How many hosts reached, and which (servers, DCs, crown jewels)?
- [ ] Is the account privileged? A domain admin spreading is Critical.
- [ ] Is this a known admin or tool, or an attacker?

Decision: confirmed attacker movement, High at least, open the war room (SOP-42); reaching servers or DCs, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What is the source (patient zero)? | Trace the movement back to the first host or account |
| Every host and account reached | Logon graph from the source; remote execution events |
| How are they authenticating? | Passwords, hashes, tickets; which credentials are compromised |
| What is the objective? | Direction of movement: toward servers, DCs, data |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the source and reached hosts | SOC, infra |
| Disable and reset the compromised accounts; revoke sessions | Identity team |
| Block the remote-execution paths (SMB, RDP) between segments as needed | Network |
| If domain admin was taken, reset KRBTGT twice and plan it | Identity team |

## 6. Eradication and recovery

- [ ] Remove persistence on every reached host; rebuild where root or admin was obtained.
- [ ] Reset all credentials the attacker could have, including service accounts.
- [ ] Tier admin accounts and restrict lateral paths (SMB, RDP) going forward.
- [ ] Monitor closely for 30 days.

## 7. Communication

SOC lead and infra at once; CISO and the war room for reaching servers or DCs. Use out-of-band channels if domain admin is compromised.

## 8. Evidence to keep

The logon graph, remote-execution events, the compromised accounts, and host timelines for patient zero and key reached hosts.

## 9. Lessons learned

Why could one account reach so many hosts? Is admin access tiered? Are SMB and RDP restricted between segments? Detections to add: host-to-many-hosts logons, remote execution, pass-the-hash and ticket abuse.
