---
id: TPL-22
title: Detection Rule Documentation
owner: Detection Engineer (L3)
used: One record per detection rule
summary: The record of a detection: what it catches, how, its severity and response, and its test and review history, so every rule is owned, understood and maintainable.
---
## 1. Rule details

| Field | Entry |
|---|---|
| Rule ID | [ ] |
| Name | [ ] |
| Owner | [ ] |
| Status | [experimental / log-only / production / retired] |
| Platform(s) | [SIEM, EDR; Sigma if portable] |

## 2. What it detects

| Field | Entry |
|---|---|
| Behaviour | [plain-language description] |
| ATT&CK technique(s) | [Txxxx] |
| Log source(s) | [ ] |
| Related playbook | [ ] |

## 3. Logic

[The detection logic, or a reference to it in the detection repository.]

```
[rule or query]
```

## 4. Severity and response

| Field | Entry |
|---|---|
| Severity | [ ] |
| What the analyst does when it fires | [runbook step] |
| Known false positives | [ ] |
| Tuning applied | [ ] |

## 5. Testing

| Test | Result | Date |
|---|---|---|
| True positive (fires on the real thing) | [ ] | [ ] |
| False positive (quiet on normal traffic) | [ ] | [ ] |

## 6. History

| Date | Change | By |
|---|---|---|
| | [created / tuned / promoted / retired] | |

| Field | Entry |
|---|---|
| Review date | [ ] |
