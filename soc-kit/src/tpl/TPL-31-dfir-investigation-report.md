---
id: TPL-31
title: DFIR Investigation Report
owner: Incident Responder (L3)
audience: L3 analysts, incident leads, legal, management
review: Per investigation
summary: A fill-in report for a digital forensics investigation of a compromised host or incident: what happened, how, what was taken, the evidence, and the recommendations. Written so it stands up to management, auditors, insurers or a court.
---
## Document control

| Field | Value |
|---|---|
| Report ID | DFIR-[YYYY]-[NN] |
| Related incident | INC-[YYYY]-[NN] |
| Classification | Confidential |
| Status | Draft / Final |
| Author | [name, role] |
| Reviewed by | [name, role] |
| Date | [date] |

## 1. Executive summary

Two or three sentences in plain language for leadership: what happened, the impact, and the current status. No jargon.

[For example: A production Linux server was compromised through an exposed service and used to run a cryptominer for about three days. The attacker reached no other systems and no customer data was taken. The server has been rebuilt and the entry closed.]

## 2. Scope and authorisation

| Field | Value |
|---|---|
| Systems investigated | [hosts, with role] |
| Time period examined | [from] to [to] |
| Authorised by | [name, role] |
| Legal hold applied | Yes / No |
| Constraints | [any limits on the investigation] |

## 3. Timeline (UTC)

| Time | Event | Evidence source |
|---|---|---|
| [time] | [initial access] | [source] |
| [time] | [execution] | [source] |
| [time] | [privilege escalation] | [source] |
| [time] | [persistence] | [source] |
| [time] | [lateral movement] | [source] |
| [time] | [data access or exfiltration] | [source] |
| [time] | [detection] | [source] |
| [time] | [containment] | [source] |

## 4. Findings

### 4.1 Initial access

How the attacker got in, with evidence. [Vector, time, and the evidence that shows it.]

### 4.2 Execution

What the attacker ran: tools, commands, malware. [With artefacts and hashes.]

### 4.3 Privilege escalation

Whether and how the attacker gained higher privilege. [Method and evidence.]

### 4.4 Persistence

What the attacker planted to stay: accounts, tasks, services, cron, keys. [Each, with evidence, and whether removed.]

### 4.5 Lateral movement

Whether the attacker moved to or from this host, and where. [With evidence.]

### 4.6 Data impact

What data was accessed, staged or exfiltrated, and whether it is sensitive or regulated. [With evidence, and the basis for any "no data taken" conclusion.]

### 4.7 Anti-forensics

Log clearing, timestomping, tool deletion, rootkits. [What was found, and how it affected the investigation.]

### 4.8 Dwell time and current status

| Field | Value |
|---|---|
| First attacker activity | [time] |
| Last attacker activity | [time] |
| Dwell time | [duration] |
| Attacker access at time of report | Removed / Still possible / Unknown |

## 5. Indicators of compromise

| Type | Value | Context |
|---|---|---|
| IP | [value] | [C2, source, etc.] |
| Domain | [value] | [ ] |
| File hash | [SHA-256] | [malware, tool] |
| Account | [value] | [created, abused] |
| Other | [value] | [ ] |

## 6. Evidence collected

| Evidence ID | Description | Tool and version | SHA-256 | Storage |
|---|---|---|---|---|
| [ID] | [memory image, disk image, triage] | [tool] | [hash] | [location] |

Chain of custody is recorded separately (TPL-12) for each item.

## 7. Assessment

An honest judgement: what is confirmed, what is suspected, and what could not be determined and why (for example a logging gap). State confidence levels. Do not overstate.

## 8. Recommendations

| Recommendation | Owner | Priority |
|---|---|---|
| [Rebuild the host from a known-good image] | [owner] | [high] |
| [Rotate all secrets the host held] | [owner] | [high] |
| [Close the entry vector: patch, MFA, remove exposure] | [owner] | [high] |
| [Add detections for the techniques used] | [SOC] | [medium] |
| [Other] | [owner] | [ ] |

## 9. Lessons for the post-incident review

Point to the Post-Incident Review (TPL-10). The investigation feeds the blameless review: what controls were missing, what was detected late, and what to improve.

---

Notes for the author: keep findings tied to evidence; separate fact from inference; write so a non-technical reader understands the summary and a technical reader can follow the detail. If the case may reach court, keep the chain of custody strict and consider an outside forensic firm.
