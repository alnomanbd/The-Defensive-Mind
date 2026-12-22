---
id: TPL-28
title: On-Call Log
owner: SOC Lead
used: One log per on-call week (or rotation)
summary: The record of what happened during an on-call period: who was on, what paged, what was done, and what to hand over, so out-of-hours work is visible and nothing is dropped.
---
## 1. On-call period

| Field | Entry |
|---|---|
| Period | [dates] |
| Primary on-call | [name] |
| Backup | [name] |
| Escalation contact | [name] |

## 2. Paging log

One row per page or out-of-hours event.

| Date and time (UTC) | What paged | Severity | Action taken | Incident ID |
|---|---|---|---|---|
| | | | | |
| | | | | |

## 3. Summary

| Field | Entry |
|---|---|
| Number of pages | [ ] |
| Incidents raised | [ ] |
| Anything still open | [ ] |
| False or noisy pages (to tune) | [ ] |

> NOTE: Note false or noisy pages here. Out-of-hours paging should be rare and always worth the interruption; repeated noise pages are a tuning job, not an acceptable cost.

## 4. Handover

[What the next on-call or the day team needs to know: open incidents, containment still in place, pending actions, anything to watch.]

## 5. Wellbeing

| Field | Entry |
|---|---|
| Heavy or disruptive period? | [yes / no] |
| Rest or time-off follow-up needed? | [ ] |
