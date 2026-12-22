---
id: PB-29
title: USB and Removable Media
owner: SOC Lead
audience: SOC analyst (L1/L2)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond to removable-media events: data copied out to a USB stick (possible exfiltration or insider), or malware brought in from one. Removable media is a two-way risk.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-29 |
| **Default severity** | Medium; High for large sensitive-data copy or malware introduced |
| **Escalate to Critical when** | Large volumes of sensitive data are copied out, or an insider case, or malware spreads from the device |
| **MITRE ATT&CK** | T1052 Exfiltration Over Physical Medium, T1052.001 Exfiltration over USB, T1091 Replication Through Removable Media, T1200 Hardware Additions |
| **Typical alerts** | A large copy to a USB device, a new or unapproved device on a sensitive host, malware detected from removable media, device-control block or exception |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Removable media is a two-way risk: data can walk out on a stick, and malware can walk in. The two cases need different responses. Data leaving is a possible exfiltration or insider matter; malware arriving is a host compromise. Success for the defender: data movement to removable media is assessed (and the insider process followed if needed), and any malware from a device is contained. See also SOP-22.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| A large copy of files to a USB device | EDR device control, file audit |
| A new or unapproved device on a sensitive host | EDR, Windows 6416 |
| Malware detected originating from removable media | EDR, antivirus |
| A device-control block or exception request | EDR device control |

**False positives:** approved use of removable media, IT using a device, a legitimate data transfer.

## 3. Triage (first 15 to 30 minutes)

- [ ] What happened: data out, a new device, or malware in?
- [ ] Who and where: the user and host, and whether either is sensitive.
- [ ] For data out: how much, what kind, and is there an approved exception?
- [ ] For malware: did it run, and on what?

Decision: approved use, close with a note; large sensitive-data copy with no exception, possible exfiltration or insider (PB-13, PB-14); malware from the device, contain the host (PB-08).

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Data out: what was copied, and is it sensitive? | File audit, the files copied, classification |
| Is the user a leaver or under concern? | HR (quietly), via the insider process |
| Malware in: did it execute and spread? | EDR process and network activity |
| The device: serial, seen on other hosts? | Device-control logs |

## 5. Containment

| Action | Owner |
|:---|:---|
| For malware: isolate the host | SOC |
| For data out by an insider: follow the insider process before acting | SOC manager, HR, legal |
| Block the device and, if needed, tighten removable-media policy | Endpoint team |

## 6. Eradication and recovery

- [ ] For malware: clean or rebuild the host, remove the threat.
- [ ] For data out: assess the exposure; recover or confirm deletion where possible.
- [ ] Review removable-media policy and exceptions; block or restrict by default.
- [ ] Monitor as appropriate.

## 7. Communication

SOC lead; for an insider case, HR and legal through the agreed channel; CISO and privacy for a sensitive-data exposure.

## 8. Evidence to keep

The device-control logs, the files copied or the malware and hash, the device serial, and the host or user activity.

## 9. Lessons learned

Was removable media controlled by default? Were exceptions time-limited? Detections to add or tune: large USB copies, new devices on sensitive hosts, malware from removable media.
