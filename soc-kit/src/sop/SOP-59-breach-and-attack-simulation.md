---
id: SOP-59
title: Breach and Attack Simulation Programme
owner: Detection Engineer (L3)
audience: Detection engineers, SOC manager
review: Every 12 months
summary: How to run a continuous breach and attack simulation (BAS) programme: automatically and regularly test whether your detections and controls actually catch known techniques, and fix the gaps.
---
## 1. Purpose

Breach and attack simulation (BAS) runs known attacker techniques against your environment, safely and repeatedly, to prove what your detections and controls catch. Unlike a one-off purple team, BAS runs continuously, so coverage does not silently decay. This procedure runs a BAS programme and acts on its results.

> NOTE: Detections rot. A rule that worked last quarter can be broken by a logging change, a tool update, or an attacker adjustment. BAS catches that decay by testing continuously, so you find a broken detection in a test, not during a real attack.

## 2. Scope

The breach and attack simulation programme for [ORGANISATION], run on agreed systems with authorisation.

## 3. Tools

| Tool | Use |
|---|---|
| Atomic Red Team | Single ATT&CK techniques, scriptable, good for a continuous baseline |
| MITRE Caldera | Chained adversary emulation |
| Infection Monkey | Lateral movement and segmentation testing |
| Commercial BAS platforms | Continuous, managed simulation across the kill chain |

## 4. Running the programme

- [ ] Agree scope, systems and safety limits; run only on authorised systems.
- [ ] Choose a set of techniques to test, mapped to ATT&CK and to your real risk.
- [ ] Run them on a schedule (continuously or regularly), not once.
- [ ] For each run, record: technique, expected detection, actual result (fired, logged only, not seen).
- [ ] Clean up after each test.

## 5. Acting on results

The programme is only useful if gaps get fixed.

| Result | Action |
|---|---|
| Detection fired | Coverage confirmed for now |
| Logged only | Build an alerting rule if the behaviour warrants it |
| Not seen | Build a detection (SOP-13) or fix the logging gap |
| A previously working detection now fails | Investigate why (logging, tool change) and fix |

## 6. Track coverage over time

- [ ] Maintain an ATT&CK coverage view updated by BAS results, honestly.
- [ ] Watch the trend: is coverage improving, and are regressions caught quickly?
- [ ] Report coverage and gaps to leadership as a measure of real detection capability.

## 7. Safety

- [ ] Run only on authorised systems, with agreed limits and a stop signal.
- [ ] Coordinate with the SOC so simulated attacks are not mistaken for real ones (or deliberately not told, to test real detection, by agreement).
- [ ] Never run techniques that could damage production without explicit sign-off.

## 8. Review

Reviewed every 12 months.
