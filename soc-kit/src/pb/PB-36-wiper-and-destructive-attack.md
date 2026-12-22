---
id: PB-36
title: Wiper and Destructive Attack
owner: Incident Lead
audience: SOC analyst (L2/L3), incident lead, IT
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond to a destructive attack: malware or actions that delete or corrupt data and systems, not for ransom but to cause damage. Speed is everything, because the goal is destruction.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-36 |
| **Default severity** | Critical; the goal is irreversible damage |
| **Escalate to Critical when** | Always Critical once destruction is confirmed on any system |
| **MITRE ATT&CK** | T1485 Data Destruction, T1561 Disk Wipe, T1561.001 Disk Content Wipe, T1561.002 Disk Structure Wipe, T1490 Inhibit System Recovery |
| **Typical alerts** | Mass file deletion or corruption, a wiper binary, boot records or disk structures destroyed, systems failing to boot, backups being deleted, EDR destructive-behaviour alert |
| **Owner** | Incident Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A wiper or destructive attack aims to destroy, not to extort: it deletes or corrupts data, disk structures or systems to cause maximum damage and downtime. Unlike ransomware, there is no decryption to buy; the only recovery is clean backups. Speed is everything, because every minute is more destruction. Success for the defender: the spread is stopped immediately, backups are protected, and recovery runs from known-good copies. This is run as a major incident (SOP-42) from the first minute.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Mass file deletion or corruption | EDR, file server audit |
| A wiper binary or destructive behaviour | EDR |
| Boot records or disk structures destroyed; systems not booting | EDR, system logs, reports |
| Backups or shadow copies being deleted | Backup console, EDR |

## 3. Triage (first minutes)

- [ ] Is destruction happening now? Check the rate and which systems.
- [ ] How many systems, and which (crown jewels, servers)?
- [ ] Are backups still intact?
- [ ] Declare a Critical major incident immediately and open the war room (SOP-42).

> DANGER: A wiper destroys as it runs. Containment cannot wait for full investigation. Isolate affected and at-risk systems immediately, protect backups at once, and only then investigate. Minutes of delay are more systems lost.

## 4. Investigation (in parallel with containment)

| Question | Where to look |
|:---|:---|
| How is it spreading? | The deployment method: remote execution, a scheduled task, GPO, a worm |
| Which account and host launched it? | Execution source |
| How did they get in and gain the access to deploy? | Trace the intrusion |
| Are backups affected? | Backup console and integrity |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate affected and at-risk systems immediately | SOC |
| Protect backups: take them offline or read-only; stop deletion | Backup owner |
| Disable the accounts and block the paths used to deploy | Identity, network |
| Cut the spread (SMB, RDP, deployment tools) between segments | Network |

## 6. Eradication and recovery

- [ ] Remove the wiper and the attacker's access and persistence.
- [ ] Close the entry point.
- [ ] Rebuild destroyed systems and restore data from clean backups, in business priority order.
- [ ] Verify backups are clean before restoring.
- [ ] Reset all credentials the attacker could have.
- [ ] Monitor closely during and after recovery.

## 7. Communication

Immediately by phone to the incident lead, SOC manager and CISO; executives within the hour; legal, and law enforcement as legal decides. Run the communication rhythm of a major incident (SOP-43).

## 8. Evidence to keep

The wiper binary and hash, memory and disk images of affected systems where possible, the deployment evidence, and the full timeline.

## 9. Lessons learned

How did the attacker get the access to deploy destruction widely? Were backups immutable and offline? How fast was the spread stopped? Detections to add: mass deletion, wiper behaviour, backup deletion, mass remote deployment.
