---
id: SOP-46
title: Purple Team Exercise
owner: Detection Engineer (L3)
audience: L3 analysts, detection engineers, red team or testers
review: Every 12 months
summary: How to run a purple team exercise: run real attacker techniques while the SOC watches, to prove detections work, find gaps, and fix them. The fastest honest test of whether the SOC can actually see attacks.
---
## 1. Purpose

A purple team exercise runs real attacker techniques (red) while the SOC watches and responds (blue), together, to prove what the SOC detects and find what it misses. Unlike a tabletop, it tests the actual tools and detections, not just the plan. This procedure runs one safely and turns every gap into a fix.

> WARNING: Purple team exercises run real techniques. Run them only on authorised test systems or in a controlled way agreed in advance, never as a surprise against production without sign-off. Agree scope, systems, timing and a stop signal before starting.

## 2. Scope

Purple team exercises for [ORGANISATION], run on test systems or against agreed scope with authorisation.

## 3. Plan it

- [ ] Agree scope, systems, timing, and who is informed (and who is deliberately not, to test real detection).
- [ ] Choose techniques that matter: from your ATT&CK coverage gaps and your real threats.
- [ ] Decide tools: Atomic Red Team (single techniques), MITRE Caldera (chained emulation), Infection Monkey (lateral movement and segmentation).
- [ ] Agree a stop signal and safety limits.
- [ ] Prepare to record, for each technique, the expected detection and the actual result.

## 4. Run it

1. Run each technique in the agreed order on the agreed systems.
2. For each, record: did a detection fire, did it only log, or was it not seen at all?
3. The blue team investigates as if it were real where that is part of the test.
4. Keep both sides talking: purple means working together, sharing what the red side did and what the blue side saw.

## 5. Record results

| Technique (ATT&CK) | Expected detection | Actual result | Fix |
|---|---|---|---|
| [Txxxx] | [rule or alert] | Fired / logged only / not seen | [detection or logging change] |

## 6. Close every gap

- [ ] "Not seen" becomes a new detection to build (SOP-13) or a logging gap to fix.
- [ ] "Logged only" becomes an alerting rule if the behaviour warrants it.
- [ ] Update the ATT&CK coverage map with what you proved, honestly.
- [ ] Re-test the fixes in the next exercise.

> NOTE: The value is in the gaps you close, not the techniques you caught. A purple team that caught everything either tested only what it already detects, or was not honest about the misses. Chase the misses.

## 7. Cadence

- [ ] Run purple team exercises on a schedule; coverage decays as systems change.
- [ ] Rotate the techniques so you test across the ATT&CK matrix over time.
- [ ] Record each exercise and its results (TPL-30).

## 8. Review

Reviewed every 12 months.
