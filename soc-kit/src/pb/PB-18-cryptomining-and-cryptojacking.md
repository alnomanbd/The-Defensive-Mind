---
id: PB-18
title: Cryptomining and Cryptojacking
owner: SOC Lead
audience: SOC analyst (L1/L2), cloud and infra teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond to unauthorised cryptocurrency mining on your systems or cloud: find the miner, work out how the attacker got in, and treat the mining as a symptom of a compromise, not just a cost problem.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-18 |
| **Default severity** | High; the real issue is the underlying compromise, not the mining itself |
| **Escalate to Critical when** | The miner is on a critical system, or the access used could reach data or spread |
| **MITRE ATT&CK** | T1496 Resource Hijacking, T1078 Valid Accounts, T1190 Exploit Public-Facing Application, T1610 Deploy Container |
| **Typical alerts** | High sustained CPU, a process contacting a mining pool, GPU instances started in an unused cloud region, a billing spike, threat-intel hit on a mining pool domain |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Cryptomining (cryptojacking) uses your compute, on a server, endpoint, container or cloud account, to mine cryptocurrency for the attacker. The mining is annoying and costly, but the important point is that **it means someone got in**. Treat the miner as a symptom: find and close the entry, and check what else the access could reach. Success for the defender: the miner is removed, the entry is closed, and the compromise is fully scoped, not just the CPU freed.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| High, sustained CPU (or GPU) with no business reason | Host and cloud metrics |
| A process connecting to a known mining pool | EDR, proxy, DNS, threat intel |
| GPU instances started in an unused cloud region | Cloud audit logs |
| A billing spike | Cloud billing alerts |
| A miner binary (often disguised) on a host | EDR, file integrity |

**False positives:** legitimate heavy compute (rendering, data processing), a planned GPU workload.

## 3. Triage (first 15 to 30 minutes)

- [ ] Confirm it is mining: the process, its pool connection, the resource use.
- [ ] Which system or account, and what can it reach?
- [ ] How did they get in: a vulnerability, stolen credentials, an exposed service, a leaked cloud key?
- [ ] Preserve evidence (the binary, memory if a host) before removing, so you can learn how they got in.

Decision: confirmed mining, High; treat it as a compromise and scope the entry, do not just kill the process.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| How did they get in? | Logs around when the miner appeared: logins, exploited service, cloud key use, container deploy |
| Is there persistence? | Cron, services, startup, cloud identities or functions the attacker created |
| What else could the access reach? | The account's or host's permissions, data, and network |
| Is it only mining, or more? | Check for data access, lateral movement, other tools |

## 5. Containment

| Action | Owner |
|:---|:---|
| Preserve evidence, then stop the miner process and remove its persistence | SOC, infra |
| Close the entry: patch, reset credentials, deactivate a leaked key (PB-16) | Owners |
| Block the mining pool and attacker infrastructure | SOC, network |
| For cloud, stop attacker resources after snapshots; remove attacker identities | Cloud team |

## 6. Eradication and recovery

- [ ] Rebuild a compromised host or container from a known-good image.
- [ ] Rotate secrets the system or account held.
- [ ] Fix the entry and confirm it is closed.
- [ ] For cloud, request a billing adjustment for the fraudulent usage.
- [ ] Monitor for 30 days for the miner's return or the same entry.

## 7. Communication

SOC lead and the system or cloud owner; CISO if a critical system or a wider compromise; finance for a cloud billing impact.

## 8. Evidence to keep

The miner binary and hash, memory image if a host, logs showing the entry, and the cloud audit and billing records.

## 9. Lessons learned

How did the attacker get in, and why was that path open? Could an exposed service, weak credential or leaked key be prevented? Detections to add: sustained high CPU, mining-pool connections, GPU instances in unused regions, billing anomalies.
