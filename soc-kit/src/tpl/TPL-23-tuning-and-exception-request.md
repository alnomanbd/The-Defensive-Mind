---
id: TPL-23
title: Tuning and Exception Request
owner: Detection Engineer (L3)
used: To request a tuning change or an exception to a rule
summary: A short form to request tuning a noisy rule or adding an exception, recorded so a change that reduces what you can see is a decision with an owner and a review date, not a quiet blind spot.
---
## 1. Request

| Field | Entry |
|---|---|
| Request ID | [TUNE-YYYY-NN] |
| Requested by | [name] |
| Date | [ ] |
| Rule affected | [rule ID and name] |

## 2. The problem

| Field | Entry |
|---|---|
| What is wrong | [too noisy / false positives / too broad] |
| Evidence | [how often, what is causing it] |
| Impact on the SOC | [ ] |

## 3. Proposed change

| Field | Entry |
|---|---|
| Change type | [tighten logic / specific exclusion / raise threshold / lower severity] |
| Exactly what changes | [ ] |
| What it excludes or stops detecting | [be honest about the blind spot created] |

> WARNING: A broad exclusion is a hole cut in the detection. Prefer tightening the logic over excluding scope. State clearly what this change stops detecting, so the risk is a decision and not a surprise.

## 4. After the change

| Field | Entry |
|---|---|
| Re-tested that it still catches the attack? | [yes / no] |
| False positives reduced? | [ ] |

## 5. Approval and review

| Field | Entry |
|---|---|
| Approved by | [name, role] |
| Review date (for an exception) | [ ] |
| Temporary or permanent | [ ] |
