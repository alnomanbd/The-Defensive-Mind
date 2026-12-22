---
id: SOP-63
title: OT and IoT Security Monitoring
owner: SOC Lead with the OT team
audience: L2 and L3 analysts, OT and facilities teams
review: Every 12 months
summary: How to monitor operational technology (OT) and Internet of Things (IoT) safely: devices that run physical processes, where availability and safety come first and you often cannot patch or scan like IT.
---
## 1. Purpose

Operational technology (OT) runs physical processes (manufacturing, utilities, building systems); IoT devices are connected sensors and gadgets. They are different from IT: you often cannot patch, scan or reboot them freely, and an outage can be a safety issue. This procedure monitors them safely, so the SOC can detect threats without disrupting the physical process.

> WARNING: In OT, availability and safety come before everything. An action that is routine in IT (scanning a device, isolating a host, forcing a reboot) can stop a physical process or create a safety hazard in OT. Never take an OT action without the OT team and an understanding of the physical impact.

## 2. Scope

Monitoring OT and IoT environments for [ORGANISATION], done jointly with the OT or facilities team.

## 3. How OT differs from IT

| Aspect | IT | OT |
|---|---|---|
| Priority | Confidentiality, then integrity, then availability | Safety and availability first |
| Patching | Regular | Rare; long maintenance windows; some systems never patched |
| Scanning | Normal | Can crash fragile devices; often passive-only |
| Isolation and reboot | Routine | Can stop a physical process; needs OT sign-off |
| Lifespans | Years | Decades; legacy protocols |

## 4. How to monitor OT safely

- [ ] Prefer passive monitoring: watch network traffic without probing devices.
- [ ] Use OT-aware tools that understand industrial protocols (for example Modbus, DNP3, S7).
- [ ] Watch the boundary between IT and OT closely; most OT attacks come through IT.
- [ ] Baseline normal OT traffic; OT communication is usually regular and predictable, so anomalies stand out.
- [ ] Do not run active IT scanners against OT devices without OT approval.

## 5. What to watch for

| Signal | Concern |
|---|---|
| New or unexpected device on the OT network | Unauthorised connection |
| IT-to-OT traffic that is not normal | A path for an attack to cross from IT |
| Changes to controller logic or configuration | Tampering with the physical process |
| Unusual commands to industrial devices | Possible manipulation |
| Remote access to OT from outside | Often the entry point; monitor tightly |

## 6. Responding in OT

1. Triage with the OT team; understand the physical impact before any action.
2. Do not isolate, reboot or block in OT without OT sign-off and a safety check.
3. Favour containing at the IT-to-OT boundary (where it is safer) over acting on the OT device itself.
4. For a safety-affecting threat, follow the OT safety and emergency process, not just the IT incident process.

## 7. Prepare

- [ ] Map the OT and IoT assets and the IT-to-OT boundary with the OT team.
- [ ] Agree in advance what the SOC may and may not do in OT.
- [ ] Build joint runbooks with the OT team for likely scenarios.

## 8. Review

Reviewed every 12 months.
