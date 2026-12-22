---
id: SOP-37
title: Live Response and Triage Collection
owner: Incident Responder (L3)
audience: L2 and L3 analysts, forensic responders
review: Every 12 months
summary: How to collect fast, high-value triage data from a live host (Windows or Linux) during an incident, using free tools, without destroying evidence.
---
## 1. Purpose

In many incidents you do not need a full disk image; you need the key artefacts fast, from a running system, to answer what happened. This procedure collects that triage data safely and consistently, preserving more volatile evidence first.

## 2. Scope

Live response and triage collection from running Windows and Linux hosts for [ORGANISATION].

## 3. Before you start

- [ ] Confirm authorisation and the reason.
- [ ] Prepare trusted tools and external storage; do not install tools onto the suspect host where avoidable.
- [ ] Remember minimal change: do not browse the machine first; your actions are recorded too.

> NOTE: Collect the volatile things first (memory and live state) if they are in scope, before a triage package that reads the disk. See the order of volatility in SOP-36.

## 4. Windows triage

| Tool | Collects |
|---|---|
| Velociraptor | Remote triage collection across hosts (recommended for fleets) |
| KAPE | Targeted artefact collection (SANS triage target) |
| Built-in commands | A quick state capture when no tools are available |

Quick state capture to external media when no tools are available:

```bat
tasklist /v > E:\triage\tasklist.txt
netstat -anob > E:\triage\netstat.txt
query user > E:\triage\users.txt
schtasks /query /fo LIST /v > E:\triage\schtasks.txt
wmic service get name,pathname,startmode,state > E:\triage\services.txt
```

## 5. Linux triage

| Tool | Collects |
|---|---|
| Velociraptor | Remote triage across hosts |
| UAC | Unix-like Artifacts Collector, targeted triage |
| Built-in commands | Quick state capture |

```bash
ps auxwwf > /mnt/evidence/ps.txt
ss -tupan > /mnt/evidence/ss.txt
who -a > /mnt/evidence/who.txt
last -Faiwx > /mnt/evidence/last.txt
crontab -l > /mnt/evidence/cron_root.txt; ls -la /etc/cron.* >> /mnt/evidence/cron_root.txt
find / -xdev -mtime -7 -type f 2>/dev/null > /mnt/evidence/modified_7d.txt
```

## 6. After collection

- [ ] Hash the collection (SHA-256) and record it in the chain of custody (SOP-36).
- [ ] Store on dedicated, encrypted storage.
- [ ] Analyse a copy, not the original.
- [ ] Build a timeline from the artefacts (process creation, logons, file changes).

## 7. What triage answers

- What processes ran, and their network connections.
- Who logged on, when, and from where.
- Persistence: scheduled tasks, services, autoruns, cron.
- Recently created or modified files.
- Signs of the attacker's tools and activity.

## 8. Review

Reviewed every 12 months.
