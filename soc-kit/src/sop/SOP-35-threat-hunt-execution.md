---
id: SOP-35
title: Threat Hunt Execution
owner: Threat Hunter (L3)
audience: L3 analysts, threat hunters, detection engineers
review: Every 12 months
summary: How to run a structured threat hunt: form a hypothesis, search, investigate, conclude, and turn any reliable finding into a detection, recording the hunt either way.
---
## 1. Purpose

Hunting looks for attackers no rule has caught, driven by a hypothesis rather than an alert. This procedure makes hunts structured and repeatable, so they find real gaps and feed the detection library, instead of being an occasional, unrecorded poke around.

> NOTE: A hunt assumes something got through. Its value is in the method and the record, not only in a catch. "We looked and found nothing" is a real, useful result, and often reveals a logging gap.

## 2. Scope

Structured threat hunts run by the SOC of [ORGANISATION].

## 3. Procedure

### 3.1 Form a hypothesis

- [ ] Make it specific and testable: "attackers are using scheduled tasks for persistence on our servers", not "find evil".
- [ ] Base it on intel, an incident, an anomaly, or how attackers behave (an ATT&CK technique).
- [ ] Decide what a hit would look like before you search.

### 3.2 Gather the data

- [ ] Identify the log source that would show the behaviour.
- [ ] Confirm the data exists and covers the period; a gap here is itself a finding.

### 3.3 Search and investigate

1. Search broadly for the pattern, then narrow.
2. Investigate the hits; most will be benign. Understand why, that is how you learn normal.
3. Pivot on anything genuinely suspicious as you would any investigation.

### 3.4 Conclude honestly

| Result | Meaning |
|---|---|
| Found something | Work it as an incident; it was a real catch |
| Found nothing | Record it; you looked and the hypothesis did not hold |
| Could not tell | Often a logging gap; raise it to fix |

### 3.5 Close the loop

- [ ] Turn any reliable signal into a tested detection (SOP-13), so it is caught automatically next time.
- [ ] Record the hunt: hypothesis, data, method, result, and any detection or logging follow-up.

## 4. Using models

Use a repeatable model to structure hunts, for example PEAK (prepare, execute, act with knowledge) or TaHiTI (targeted hunting integrating threat intelligence). Organise hunts by ATT&CK tactic so you cover the ground methodically rather than hunting the same few things.

## 5. Cadence

- [ ] Run hunts on a regular schedule, not only after an incident.
- [ ] Keep a hunt library so hunts are reusable and coverage is visible.
- [ ] Share findings with the team; knowledge should not live in one hunter's head.

## 6. Records

Every hunt is recorded, including negative results, in the hunt library or case system.

## 7. Review

Reviewed every 12 months.
