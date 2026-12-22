---
id: TPL-25
title: Change Request
owner: SOC Manager
used: Per change to the SOC's own systems or detections
summary: A short form to propose, approve and record a change to the SOC's machinery (SIEM, pipelines, detections, automations), so a change does not quietly break detection or create a blind spot.
---
## 1. Change

| Field | Entry |
|---|---|
| Change ID | [CHG-YYYY-NN] |
| Requested by | [name] |
| Date | [ ] |
| What changes | [plain-language description] |
| Systems affected | [SIEM / pipeline / detection / automation / integration] |

## 2. Why

[The reason for the change and the expected effect.]

## 3. Risk

| Field | Entry |
|---|---|
| Could this reduce detection or create a blind spot? | [yes / no, explain] |
| Blast radius | [ ] |
| Rollback plan | [how to undo it] |

## 4. Testing

| Field | Entry |
|---|---|
| Tested in a sandbox or staged? | [yes / no] |
| For a detection change, re-tested it still fires? | [yes / no / not applicable] |

## 5. Approval

| Field | Entry |
|---|---|
| Approved by | [role appropriate to the change] |
| Approved date | [ ] |

## 6. Result

| Field | Entry |
|---|---|
| Applied by and date | [ ] |
| Intended effect confirmed? | [ ] |
| Detection and collection intact? | [ ] |

> NOTE: Record every change here. When a detection later goes silent or a source stops, the first question is "what changed?" This log answers it in seconds.
