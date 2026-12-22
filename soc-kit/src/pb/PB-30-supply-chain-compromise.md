---
id: PB-30
title: Supply Chain Compromise
owner: SOC Lead
audience: SOC analyst (L2/L3), IT and procurement
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a trusted supplier, software update or dependency is compromised and used to attack you: a poisoned update, a backdoored library, or a breached provider with access to your systems.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-30 |
| **Default severity** | High; Critical when the compromised component is widely deployed or deeply trusted |
| **Escalate to Critical when** | A widely deployed update or a provider with broad access is compromised, affecting many systems |
| **MITRE ATT&CK** | T1195 Supply Chain Compromise, T1195.002 Compromise Software Supply Chain, T1199 Trusted Relationship, T1072 Software Deployment Tools |
| **Typical alerts** | A vendor advisory of a compromised product or update, suspicious behaviour from trusted software after an update, a breached supplier with access to you, a backdoored dependency flagged |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A supply chain compromise turns something you trust against you: a software update with a backdoor, a poisoned open-source dependency, or a supplier or managed provider that is breached and has access to your systems. Because the component is trusted and often widely deployed, the impact can be broad. Success for the defender: the compromised component is identified and contained, every affected system is found, and the trusted access is cut until it is safe.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| Vendor or CERT advisory of a compromised product or update | Threat intel, vendor |
| Trusted software behaving oddly after an update | EDR, logs |
| A supplier or provider reporting a breach | The supplier, news |
| A dependency flagged as backdoored or malicious | Software composition analysis, advisories |

## 3. Triage (first 15 to 30 minutes)

- [ ] What component is compromised: a product, an update, a dependency, a provider?
- [ ] Do we use it, and where? How widely is it deployed?
- [ ] What access or trust does it have in our environment?
- [ ] Is there a known-bad version, indicator or behaviour to look for?

Decision: we use it, High; widely deployed or a provider with broad access, Critical, open the war room (SOP-42).

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Which of our systems have the compromised component? | Asset inventory, software and version data |
| Is there sign of the backdoor being used? | Hunt for the known indicators and behaviour |
| What could it reach? | The component's or provider's access and permissions |
| For a provider breach: what access do they have to us? | The integration, accounts and data they can touch |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate or disable the compromised component where feasible | IT, owners |
| For a breached provider, cut or restrict their access until safe | IT, identity |
| Block the known-bad indicators | SOC |
| Apply the vendor's fixed version or workaround | IT |

## 6. Eradication and recovery

- [ ] Remove or update to a clean version of the component.
- [ ] Rebuild systems where the backdoor executed.
- [ ] Rotate secrets the component or provider could reach.
- [ ] Review and tighten third-party access and software integrity (signing, SBOM, dependency checks).
- [ ] Monitor affected systems closely.

## 7. Communication

SOC lead, IT and the affected owners; CISO and the war room for a broad impact; procurement and legal for a provider breach. Coordinate with the vendor.

## 8. Evidence to keep

The advisory, the affected systems and versions, any indicators found, and the provider access records.

## 9. Lessons learned

How much did we trust this component or provider, and could the blast radius be reduced? Do we verify software integrity and limit third-party access? Detections to add: the compromised indicators, anomalous behaviour from trusted software, provider access monitoring.
