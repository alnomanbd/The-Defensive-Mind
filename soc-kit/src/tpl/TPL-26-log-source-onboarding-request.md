---
id: TPL-26
title: Log Source Onboarding Request
owner: SOC Engineer
used: Per new log source
summary: A short form to request and track onboarding a new log source, so the data arrives complete, parsed, timed correctly, and actually used by a detection.
---
## 1. Request

| Field | Entry |
|---|---|
| Request ID | [LOG-YYYY-NN] |
| Requested by | [name] |
| Date | [ ] |
| Source | [system or application] |
| Owner of the source | [ ] |

## 2. Why

| Field | Entry |
|---|---|
| On the priority list? | [yes / no, justify] |
| What it lets us detect | [ ] |
| Related detections or use cases | [ ] |

## 3. Collection plan

| Field | Entry |
|---|---|
| Which events are needed | [not everything by default] |
| Method | [agent / syslog / API / connector] |
| Estimated volume | [ ] |
| Cost or licence impact | [ ] |

## 4. Onboarding checklist

- [ ] Data arrives at the expected volume.
- [ ] Events parse into usable fields (user, source IP, action).
- [ ] Timestamps correct and in one timezone.
- [ ] At least one detection uses the source.
- [ ] Silent-source monitoring covers it.
- [ ] Added to the log source inventory with an owner.

## 5. Completed

| Field | Entry |
|---|---|
| Onboarded by and date | [ ] |
| Detections using it | [ ] |
