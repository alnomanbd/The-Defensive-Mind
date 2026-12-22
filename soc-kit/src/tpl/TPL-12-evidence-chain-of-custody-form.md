---
id: TPL-12
title: Evidence Chain of Custody Form
owner: Incident Responder (L3)
used: One form per evidence item, from collection to disposal
summary: The written record of who held a piece of evidence, when and why, so it can be trusted later by auditors, insurers, HR or a court. One form per item; never leave a gap.
---
## 1. Evidence item

| Field | Entry |
|---|---|
| Evidence ID | [CASE-NNNN-ENN] |
| Related incident | [INC-YYYY-NN] |
| Description | [for example: memory image of host WS-0142] |
| Type | [memory image / disk image / triage package / file / document / device] |
| Source system | [host, account, or location] |

## 2. Collection

| Field | Entry |
|---|---|
| Collected by | [name, role] |
| Date and time (UTC) | [YYYY-MM-DD HH:MM] |
| Method and tool (with version) | [for example WinPmem 4.0] |
| Original or copy | [original / verified copy] |
| SHA-256 hash | [hash] |
| Storage location | [encrypted evidence store, path] |

> TIP: Hash the item at collection and write the hash here. If the hash later does not match, the evidence may have been altered, and that is exactly what this form lets you prove or disprove.

## 3. Chain of custody log

Every time the evidence changes hands or location, add a row. Never leave a gap.

| Date and time (UTC) | From | To | Reason | Hash verified? | Signature or ID |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

## 4. Disposal

| Field | Entry |
|---|---|
| Retention until | [date, or "legal hold"] |
| Disposed by | [name] |
| Date and method | [date, secure deletion or return] |
| Approved by | [name, role] |

> NOTE: Do not dispose of evidence under a legal hold. Confirm with legal before disposing of anything that may relate to legal action.
