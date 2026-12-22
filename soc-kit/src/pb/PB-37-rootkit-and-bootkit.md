---
id: PB-37
title: Rootkit and Bootkit
owner: Incident Lead
audience: SOC analyst (L3), forensic responders
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when deep, stealthy malware (a rootkit or bootkit) is suspected: code that hides below the operating system or in the boot process, hard to see and hard to remove, so the safe answer is usually rebuild.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-37 |
| **Default severity** | High; Critical on a server, domain controller or widely deployed |
| **Escalate to Critical when** | A critical system is affected, or firmware or boot-level persistence is confirmed |
| **MITRE ATT&CK** | T1014 Rootkit, T1542 Pre-OS Boot, T1542.003 Bootkit, T1014, T1562.001 Disable or Modify Tools |
| **Typical alerts** | A host that lies (processes or files hidden from its own tools), unexplained EDR gaps, integrity checks failing, firmware or boot anomalies, a rootkit scanner hit |
| **Owner** | Incident Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A rootkit hides malware below the level the operating system (and sometimes the EDR) can see; a bootkit persists in the boot process or firmware, surviving a normal reinstall. They are rare, advanced, and hard to detect and remove, so a compromised host cannot be trusted to report on itself. The safe response is almost always to rebuild, and for firmware-level threats, to consider the hardware. Success for the defender: the extent is established from off-host evidence, the host is rebuilt or replaced, and how it got there is closed.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| The host's own tools disagree with off-host data (hidden processes, files, connections) | EDR vs network and SIEM data |
| Unexplained gaps in EDR or logging | EDR health, SIEM |
| Integrity or boot checks failing; Secure Boot anomalies | System, firmware logs |
| A rootkit scanner hit (chkrootkit, rkhunter) | Scanner |

## 3. Triage (first 30 minutes)

- [ ] Why is a rootkit or bootkit suspected (what disagrees with what)?
- [ ] Which host, and how critical?
- [ ] Is it OS-level (rebuild fixes it) or firmware or boot-level (deeper)?
- [ ] Do not trust the host's own tools; corroborate from off-host.

Decision: suspected rootkit, High; firmware or boot-level, or a critical system, Critical.

> WARNING: A rootkit makes the host lie to you: its own ps, netstat, file listings and even its EDR may hide the threat. Do not trust the compromised host's output. Corroborate everything from off-host sources (network logs, SIEM, a trusted boot of the disk), and assume you cannot fully "clean" it.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What does off-host data show? | Network logs, SIEM, flows, that the host hides |
| OS-level or deeper? | Offline analysis of the disk; firmware and boot integrity |
| How did it get there, and with what privilege? | The intrusion that installed it |
| Is it elsewhere? | The same indicators across hosts |

Analyse the disk and memory offline on a trusted system; do not rely on the live host.

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the host | SOC |
| Collect memory and a disk image for offline analysis | Forensic responder |
| Disable and reset the accounts and credentials the host held | Identity team |

## 6. Eradication and recovery

- [ ] Rebuild the host from known-good media. For OS-level, a full reimage; for firmware or boot-level, reflash firmware or replace the hardware.
- [ ] Do not "clean" a rootkitted host; you cannot be sure it is gone.
- [ ] Rotate all secrets the host held.
- [ ] Close the entry.
- [ ] Monitor closely.

## 7. Communication

Incident lead and CISO; the war room for a critical system or wider spread. Consider specialist forensic help for firmware-level threats.

## 8. Evidence to keep

Off-host data showing the discrepancy, the memory and disk images, firmware details, and the host timeline.

## 9. Lessons learned

How did an advanced threat get this deep? Are Secure Boot and firmware protections in place? Detections to add: host output disagreeing with off-host data, EDR gaps, boot and firmware integrity.
