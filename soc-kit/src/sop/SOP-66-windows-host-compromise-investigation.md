---
id: SOP-66
title: Windows Host Compromise Investigation
owner: Incident Responder (L3)
audience: L2 and L3 analysts, forensic responders
review: Every 12 months
summary: How to investigate a compromised Windows host end to end: what to collect, which artefacts answer which question, what an attacker leaves behind, and what to put in the report.
---
## 1. Purpose

When a Windows machine, server or endpoint is compromised, this procedure takes you from "we think this host is compromised" to a clear answer: how they got in, what they did, what they took, and whether they are still there. It names the artefacts, the tools and what to report.

## 2. Scope

Investigating a compromised Windows endpoint or server for [ORGANISATION].

## 3. First moves (preserve before you analyse)

- [ ] Isolate the host through the EDR (keeps it powered on, preserves memory) (SOP-19).
- [ ] Capture memory if in scope, before any reboot (SOP-38).
- [ ] Collect a triage package (KAPE or Velociraptor) (SOP-37).
- [ ] Hash everything and record chain of custody (SOP-36).
- [ ] Do not browse the host or "have a look" first; minimal change.

> WARNING: Do not reboot, reimage or log in interactively to "check" before collecting memory and triage. Each of those destroys volatile evidence and overwrites artefacts that answer how the attacker got in.

## 4. The artefacts, and what each answers

Windows records a lot. These are the high-value artefacts and the question each one answers.

| Question | Artefacts |
|---|---|
| Who logged on, when, from where? | Security event log: 4624 (logon), 4625 (fail), 4634/4647 (logoff), logon type; 4672 (privileged); RDP logs |
| What ran? | Prefetch, Amcache.hve, Shimcache (AppCompatCache), Security 4688, Sysmon 1, UserAssist, BAM/DAM |
| Persistence? | Run and RunOnce registry keys, Scheduled Tasks (4698, Task folder), Services (7045), Startup folder, WMI event subscriptions, 5136 for GPO changes |
| Lateral movement? | 4624 type 3 and 10, 4648 (explicit credentials), SMB and admin share use, RDP, remote service creation |
| Files touched or staged? | $MFT, $UsnJrnl, $LogFile, LNK files, Jump Lists, Recent, Shellbags |
| Program first and last run times | Prefetch, Amcache, UserAssist |
| Browser and download activity | Browser history and downloads, Zone.Identifier (mark of the web) |
| External devices (exfiltration) | USBSTOR registry, 6416, setupapi logs |
| Credential theft | LSASS access (Sysmon 10), 4662, ntds.dit copy, mimikatz traces |
| Command and control | Sysmon 3 (network), DNS (Sysmon 22), proxy and firewall logs |
| Did they clear logs? | 1102 (security log cleared), gaps in the timeline |

## 5. Tools for Windows artefacts

| Artefact | Tool |
|---|---|
| Collection | KAPE (targeted), Velociraptor (fleet) |
| Event logs | Hayabusa, Chainsaw, EvtxECmd |
| Prefetch | PECmd (Eric Zimmerman) |
| Amcache, Shimcache | AmcacheParser, AppCompatCacheParser |
| Registry | Registry Explorer, RECmd, RegRipper |
| $MFT and filesystem | MFTECmd, The Sleuth Kit, Autopsy |
| LNK and Jump Lists | LECmd, JLECmd |
| Memory | Volatility 3, MemProcFS |
| Timeline | Plaso into Timesketch |

## 6. The investigation workflow

### 6.1 Build a timeline

1. Parse the key artefacts and combine them into one timeline (Plaso, or Hayabusa and Chainsaw for the event logs).
2. Anchor on the known event (the alert, the first sign) and work outward.
3. Look for the first malicious action (patient zero) and the most recent.

### 6.2 Answer the core questions, in order

- [ ] How did they get in? First malicious logon, exploited service, phishing payload, or malware execution.
- [ ] What did they run? Program execution artefacts around the entry time.
- [ ] Did they gain privilege? Privileged logons, new admin accounts, credential theft.
- [ ] Did they persist? Run keys, tasks, services, WMI.
- [ ] Did they move laterally? Type 3/10 logons, remote execution to other hosts.
- [ ] What did they take? Files staged or copied, archives created, outbound transfers, USB use.
- [ ] Are they still here? Active connections, recent logons, live persistence.

### 6.3 Pivot off the host

Indicators found here (accounts, IPs, hashes, tools) are swept across the environment (SOP-32) to find the full scope, because one compromised host is rarely the whole story.

## 7. What to find, as a DFIR analyst

A complete Windows investigation answers:

- [ ] Initial access vector and time.
- [ ] Every account used, and whether any were created or escalated.
- [ ] Execution: the attacker's tools and commands.
- [ ] Persistence mechanisms planted.
- [ ] Lateral movement to and from this host.
- [ ] Data accessed, staged or exfiltrated.
- [ ] Anti-forensics: log clearing, timestomping, tool deletion.
- [ ] Dwell time: first to last attacker activity.
- [ ] Whether the attacker still has access.

## 8. What goes in the report

Use the DFIR Investigation Report (TPL-31). The host section covers: the host and its role, the timeline, how they got in, what they did (execution, privilege, persistence, lateral movement, exfiltration), indicators found, dwell time, whether access remains, the evidence collected with hashes, and the recommended remediation (rebuild, reset, close the entry).

## 9. Review

Reviewed every 12 months.
