---
id: PB-45
title: Honeytoken or Canary Triggered
owner: SOC Lead
audience: SOC analyst (L1/L2)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a honeytoken or canary is triggered: bait that no legitimate user should ever touch. An interaction is one of the highest-confidence signs that an intruder is already inside.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-45 |
| **Default severity** | High; a trip is high-confidence evidence of an intruder |
| **Escalate to Critical when** | The trigger involves a privileged decoy, a server, or shows the attacker near crown jewels |
| **MITRE ATT&CK** | T1078 Valid Accounts, T1552 Unsecured Credentials, T1083 File and Directory Discovery (the attacker finding the decoy) |
| **Typical alerts** | A honeytoken (fake credential, API key) used, a canary file or document opened, a canary token accessed, a decoy account logged into, a decoy system connected to |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A honeytoken or canary is bait placed where an attacker would find it but a legitimate user has no reason to touch: a fake credential, a tempting file, a decoy account or system. Because nobody should ever interact with it, a trigger is one of the highest-confidence alerts a SOC can get. Treat it as a probable active intrusion. Success for the defender: the trigger is confirmed, the attacker's position is scoped, and how they got to the point of finding the decoy is investigated.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| A honeytoken (fake credential or key) used anywhere | The monitored credential's logs |
| A canary file or document opened or exfiltrated | Canary alerting |
| A canary token (URL, DNS, embedded) accessed | Canary token service |
| A decoy account logged into or targeted | IdP, decoy monitoring |
| A decoy system connected to or probed | Honeypot logs |

## 3. Triage (first 15 minutes)

- [ ] Which decoy tripped, and how (used, opened, accessed, connected)?
- [ ] From where: which host, user or IP interacted with it?
- [ ] Confirm it is a decoy (from the decoy inventory), not a real asset misfiring.
- [ ] Treat it seriously and fast: this is likely a real intruder.

Decision: a confirmed decoy trip, High; a privileged decoy or near crown jewels, Critical.

> WARNING: A tripped decoy almost always means an attacker is already inside, because legitimate users do not touch decoys. Do not dismiss it as noise. The question is not "is this real?" but "how did the attacker get to the point of finding this, and where else are they?"

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Who or what interacted with the decoy? | The source host, user, IP |
| How did they get there? | The source's recent history: compromise, foothold, lateral movement |
| What else have they touched? | Scope the source host and account fully |
| Is this part of a known intrusion? | Correlate with other alerts |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the source host | SOC |
| Disable and reset the involved account | Identity team |
| Treat it as an active intrusion and follow the matching playbook | SOC |

## 6. Eradication and recovery

- [ ] Work the intrusion the decoy revealed to its conclusion (scope, contain, eradicate).
- [ ] Keep and refresh the decoys; place more where useful.
- [ ] Learn how the attacker reached the decoy and close that path.
- [ ] Monitor closely.

## 7. Communication

SOC lead at once; CISO and the war room if the trip shows a serious intrusion.

## 8. Evidence to keep

The decoy trip event, the source host, user and IP, and the investigation of the intrusion it revealed.

## 9. Lessons learned

The decoy worked: how early did it catch the attacker, and how did they get that far undetected? Place decoys where attackers look, and treat every trip as a real lead. Detections to add: ensure every decoy alerts reliably and is in the inventory.
