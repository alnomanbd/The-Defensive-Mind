---
id: TPL-15
title: Threat Hunt Record
owner: Threat Hunter (L3)
used: One record per hunt, including hunts that found nothing
summary: The record of a threat hunt: the hypothesis, what was searched, what was found, and what came of it. A negative result is a real result and is recorded too.
---
## 1. Hunt details

| Field | Entry |
|---|---|
| Hunt ID | [HUNT-YYYY-NN] |
| Date | [ ] |
| Hunter | [name] |
| Driver | [intel / analytics / hypothesis / incident] |

## 2. Hypothesis

[Specific and testable. For example: "An attacker is using scheduled tasks for persistence on our servers."]

| Field | Entry |
|---|---|
| ATT&CK technique(s) | [Txxxx] |
| What a hit would look like | [ ] |
| Data source used | [ ] |
| Data coverage confirmed | [yes / no, gap noted] |

## 3. Method

[The queries or steps used. Record them so the hunt can be repeated.]

```
[query or steps]
```

## 4. Findings

| Field | Entry |
|---|---|
| Hits reviewed | [number] |
| Benign hits (and why) | [ ] |
| Suspicious or malicious findings | [ ] |
| Result | [found something / found nothing / inconclusive] |

> NOTE: "Found nothing" is a valid, useful result. Record it so the next hunter knows this was checked, and note if the reason was a logging gap rather than a clean environment.

## 5. Outcome

- [ ] Incident opened: [ID, if a real finding]
- [ ] Detection built or requested: [ID, if a reliable signal was found]
- [ ] Logging gap raised: [if data was missing]
- [ ] No action: [if truly clean]

## 6. Notes

[Anything learned about normal behaviour, data quality, or future hunts.]
