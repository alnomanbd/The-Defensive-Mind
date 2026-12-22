---
id: TPL-21
title: Detection Rule Request
owner: Detection Engineer (L3)
used: To request a new detection
summary: A short form to request a new detection: the behaviour to catch, why it matters, and the data it needs, so detections are built by risk and not at random.
---
## 1. Request

| Field | Entry |
|---|---|
| Request ID | [DR-YYYY-NN] |
| Requested by | [name] |
| Date | [ ] |

## 2. What to detect

[The attacker behaviour to catch, in plain language. For example: "a new local administrator account created outside a change window".]

| Field | Entry |
|---|---|
| ATT&CK technique(s) | [Txxxx] |
| Source of the idea | [gap / hunt / incident / intel] |
| Related playbook | [ ] |

## 3. Why it matters

| Field | Entry |
|---|---|
| Likelihood against us | [ ] |
| Impact if it succeeds | [ ] |
| Priority | [high / medium / low] |

## 4. Data needed

| Field | Entry |
|---|---|
| Log source(s) | [ ] |
| Do we collect it? | [yes / no / unknown] |
| If no, is this really a logging request? | [ ] |

## 5. Response

| Field | Entry |
|---|---|
| What the analyst should do when it fires | [the runbook step] |
| Suggested severity | [ ] |

> NOTE: A detection with no runbook produces an alert nobody knows how to handle. Say what the analyst should do when it fires, as part of the request.

## 6. Decision

| Field | Entry |
|---|---|
| Accepted? | [yes / no] |
| Rule ID (once built) | [ ] |
| Owner | [ ] |
