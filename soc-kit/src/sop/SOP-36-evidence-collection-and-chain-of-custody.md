---
id: SOP-36
title: Evidence Collection and Chain of Custody
owner: Incident Responder (L3)
audience: L2 and L3 analysts, forensic responders
review: Every 12 months
summary: How to collect and record digital evidence so it can be trusted later, by your own team, auditors, insurers, HR or a court: collect in the right order, hash everything, and record every hand that touches it.
---
## 1. Purpose

Evidence is only as good as its handling. This procedure makes sure the SOC collects digital evidence in the right order, protects its integrity, and records a defensible chain of custody, so the evidence stands up whoever later needs to rely on it.

## 2. Scope

Collecting and recording evidence during incidents for [ORGANISATION].

## 3. Four principles

| Principle | Meaning |
|---|---|
| Order of volatility | Collect what disappears first: memory and network state before disk, disk before logs that rotate |
| Integrity | Hash every item (SHA-256) at collection and every time it moves |
| Chain of custody | A written record of who had the evidence, when and why, from collection to disposal |
| Minimal change | Use trusted tools from external media; do not browse or "have a look" on the suspect machine first |

## 4. Order of volatility

| Order | What | Lost when |
|---|---|---|
| 1 | Memory (RAM): processes, connections, injected code, keys | Reboot or shutdown |
| 2 | Live system state: processes, connections, logged-on users, caches | Minutes to hours |
| 3 | Temporary files, swap, hibernation | Reboot, normal use |
| 4 | Disk: files, registry, event logs | Overwritten over days |
| 5 | Remote logs: SIEM, firewall, proxy, cloud audit | Retention period |
| 6 | Backups and archives | Retention policy |

> WARNING: EDR isolation keeps the machine powered on, so memory survives. Rebooting or reimaging destroys the most volatile evidence. Unless damage is happening right now, collect memory first.

## 5. Procedure

### 5.1 Before collecting

- [ ] Confirm authorisation; for an employee's device in an insider case, ask legal first (GOV-10).
- [ ] Plan what to collect, in volatility order.
- [ ] Prepare trusted tools and external, clean storage.

### 5.2 Collect

1. Collect in volatility order: memory and live state, then disk or triage, then logs.
2. Hash every item (SHA-256) at collection.
3. Store evidence on dedicated, encrypted storage, access limited to the investigation team.
4. Keep the original untouched; analyse a verified copy.

### 5.3 Record chain of custody

For every item, record:

| Field | Example |
|---|---|
| Evidence ID | CASE1042-E03 |
| Description | Memory image of WS-0142 |
| Collected by, date and time (UTC) | A. Analyst, 2026-11-04 10:42 |
| Tool and version | WinPmem 4.0 |
| SHA-256 | 9f2c... |
| Storage location | Evidence share (encrypted) |
| Transfers | Each with from, to, date, time, reason, signature |

## 6. When it may go to HR, legal or court

- [ ] Ask legal before collecting from an employee's device in an insider case.
- [ ] Apply a legal hold: suspend deletion of relevant logs, mailboxes and backups.
- [ ] Consider an outside forensic firm for anything likely to reach court.
- [ ] Keep the chain of custody strict; a break can make evidence worthless.

## 7. Review

Reviewed every 12 months.
