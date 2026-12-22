---
id: SOP-45
title: Tabletop Exercise
owner: SOC Manager
audience: SOC manager, incident leads, CISO, IT and business leaders
review: Every 12 months
summary: How to plan and run a tabletop exercise: a discussion-based practice of an incident, to find gaps in the plan before a real attack does.
---
## 1. Purpose

A tabletop exercise practises an incident in a meeting room before it happens for real. People talk through what they would do as a scenario unfolds, and the gaps they find (unclear ownership, missing access, no process) get fixed while it is cheap. This procedure plans and runs one.

> NOTE: The goal of a tabletop is to find gaps, not to pass a test. A tabletop where everything went perfectly either had an easy scenario or was not honest. The useful output is the list of things that were unclear or missing.

## 2. Scope

Tabletop exercises for [ORGANISATION], from SOC-only drills to full business exercises.

## 3. Plan it (2 to 3 weeks before)

- [ ] Objective: what do we want to test? For example "do we know who decides to take the shop offline during ransomware?"
- [ ] Scenario: realistic for your sector and based on recent threats.
- [ ] Participants: SOC, IT, the system owner, CISO, communications and legal; executives for business decisions.
- [ ] Injects: 5 to 8 timed pieces of new information that force decisions.
- [ ] Facilitator and observers: the facilitator runs it; observers note gaps; nobody is graded.

## 4. Run it (about 90 minutes)

| Time | Step |
|---|---|
| 0 to 10 | Rules: no-fault, think out loud, say what you would actually do, not the ideal |
| 10 to 70 | Injects one by one; after each ask: who does what, who decides, who do we tell, what do we need that we do not have |
| 70 to 85 | Hot wash: what went well, what was unclear, what was missing |
| 85 to 90 | Actions with owners and dates |

## 5. Scenarios to use

Pick scenarios that match your real risk. Common strong ones:

- [ ] Ransomware on a Friday night (isolation, who approves shutdown, backups, ransom policy, press).
- [ ] An executive's mailbox compromised and used for payment fraud (account containment, bank recall, who tells the CEO).
- [ ] Cloud keys leaked in a public repository (key revocation, cost containment, data exposure).
- [ ] A critical vulnerability actively exploited on an internet-facing system.

The Tabletop Exercise Pack (TPL-29) holds ready scenarios with injects.

## 6. After the exercise

- [ ] Capture the gaps and turn them into owned, dated actions.
- [ ] Update playbooks, the escalation matrix and contacts where the exercise found them wrong.
- [ ] Raise detection gaps as detection requests.
- [ ] Schedule the next exercise and rotate the scenario.
- [ ] Record the exercise and its actions (same format as a post-incident review).

## 7. Cadence

- [ ] Run tabletops regularly (for example quarterly for the SOC, yearly with the business).
- [ ] Vary the scenario so you do not keep testing the same muscle.

## 8. Review

Reviewed every 12 months.
