---
id: TPL-19
title: IOC Submission
owner: Threat Intelligence Analyst
used: To add an indicator of compromise to the SOC's lists
summary: A short form to submit an indicator of compromise (IOC) with the context needed to use and expire it, so lists stay trusted and do not rot.
---
## 1. Submission

| Field | Entry |
|---|---|
| Submission ID | [IOC-YYYY-NN] |
| Submitted by | [name] |
| Date | [ ] |

## 2. The indicator

| Field | Entry |
|---|---|
| Type | [IP / domain / URL / file hash / email / host artefact] |
| Value | [ ] |
| Source | [where it came from] |
| Confidence | [high / medium / low] |
| First seen | [ ] |
| Context | [malware family, campaign, incident] |

## 3. How to apply it

| Field | Entry |
|---|---|
| Action | [block / watch / enrich-only] |
| Reason for that action | [ ] |
| Expiry or review date | [ ] |

> NOTE: Do not put a low-confidence or dual-use indicator straight on the blocklist. Block only high-confidence, low-false-positive indicators; watch the rest. Set an expiry so the list stays current.

## 4. Retrospective sweep

| Field | Entry |
|---|---|
| Historical search done (30 to 90 days)? | [yes / no] |
| Any past hits? | [ ] |
| Incident opened? | [ID, if a past hit was found] |
