---
id: PB-27
title: Unauthorised Scanning and Reconnaissance
owner: SOC Lead
audience: SOC analyst (L1/L2)
review: Every 12 months, and after every real incident that used this playbook
summary: How to triage scanning and reconnaissance: constant from the internet (mostly noise), but serious when it comes from inside the network, which usually means a compromised host mapping its surroundings.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-27 |
| **Default severity** | Low for external scanning; High for internal scanning |
| **Escalate to Critical when** | Internal reconnaissance precedes or accompanies a confirmed intrusion toward crown jewels |
| **MITRE ATT&CK** | T1595 Active Scanning, T1046 Network Service Discovery, T1018 Remote System Discovery, T1087 Account Discovery, T1069 Permission Groups Discovery |
| **Typical alerts** | Port scanning, many connection attempts across hosts, Active Directory enumeration (BloodHound, AdFind), network scanners (Advanced IP Scanner), a host probing many others |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

External scanning hits every internet-facing system all day and is mostly noise handled by the perimeter. The case that matters is **internal** reconnaissance: a host inside the network scanning others, or enumerating Active Directory, which almost always means that host is already compromised and the attacker is mapping where to go next. Success for the defender: external scanning stays low-noise, and internal reconnaissance is treated as a live intrusion and investigated at once.

## 2. Triggers and detection

| Signal | Means | Log source |
|:---|:---|:---|
| External port scanning | Noise; confirm it was blocked | Firewall, IPS |
| An internal host scanning many others | Likely a compromised host | NetFlow, EDR, firewall |
| Active Directory enumeration (BloodHound, AdFind, SharpHound) | Attacker mapping privilege paths | EDR, 4662, LDAP logs |
| Network scanner tools on an endpoint | Reconnaissance | EDR |

**False positives:** your own vulnerability scanner, IT discovery tools, monitoring; confirm the source is approved.

## 3. Triage (first 15 to 30 minutes)

- [ ] Is the source external or internal? Internal is the serious case.
- [ ] Is it one of our approved scanners or monitoring?
- [ ] What is being scanned or enumerated (hosts, ports, Active Directory)?
- [ ] For an internal source, treat the host as possibly compromised.

Decision: external, blocked, approved scanner, Low, close; internal, not ours, High, investigate the host as compromised.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Which internal host is scanning, and who uses it? | Asset and user mapping |
| How did it get compromised? | The host's recent history: malware, phishing, exploit |
| What is the attacker looking for? | The scan targets: servers, DCs, data |
| Has it moved beyond recon? | Lateral movement, credential access |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the scanning host | SOC |
| Disable and reset the account if compromised | Identity team |
| Block the recon tools by hash and name | SOC |

## 6. Eradication and recovery

- [ ] Rebuild the compromised host; remove malware and persistence.
- [ ] Close the entry.
- [ ] Restrict internal scanning paths and monitor for AD enumeration.
- [ ] Monitor for 30 days.

## 7. Communication

For internal recon, SOC lead and infra; CISO if it accompanies a wider intrusion. External scanning usually needs no communication.

## 8. Evidence to keep

The scan activity, the source host, the recon tools, and the host timeline.

## 9. Lessons learned

For internal recon: how did the host get compromised? Could AD enumeration be detected and limited? Detections to add or tune: internal host scanning many others, AD enumeration tools, external scanning kept at low severity.
