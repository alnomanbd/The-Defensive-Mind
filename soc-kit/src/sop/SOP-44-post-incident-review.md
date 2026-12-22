---
id: SOP-44
title: Post-Incident Review
owner: SOC Manager
audience: SOC manager, incident leads, everyone who took part in the incident
review: Every 12 months
summary: How to run a blameless review after an incident and turn it into changes that actually happen, so each incident makes the SOC stronger instead of being a lesson paid for and thrown away.
---
## 1. Purpose

An incident without a review is a lesson paid for and discarded. This procedure runs a blameless post-incident review that finds the real causes and produces owned, dated actions, so the organisation gets safer after each incident.

> NOTE: Blameless means looking for causes in systems, processes and tools, not people. "Human error" is never a root cause; ask why the system made the error easy. The moment a review becomes about blame, people stop being honest, and you stop learning.

## 2. Scope

Reviews after incidents at [ORGANISATION].

## 3. When to hold one

| Incident | Review |
|---|---|
| P1 and P2 | Always, within [10 working days] of resolution |
| P3 with a useful lesson, a near miss, or a repeat | Short review |
| Any incident the SOC missed for more than a day | Always |
| Tabletop exercises | Yes, same format |

## 4. The review meeting (60 to 90 minutes)

| Time | Item | Led by |
|---|---|---|
| 5 min | Ground rules and purpose | Facilitator (not the incident lead) |
| 10 min | Summary: what happened, impact, key times | Incident lead |
| 30 min | Walk the timeline: at each point, what did we know, what did we do, what would have helped | Everyone |
| 15 min | What went well, what did not | Everyone |
| 15 min | Root causes and actions | Facilitator |
| 5 min | Owners, dates, follow-up date | Facilitator |

## 5. Finding real causes

Ask across the whole lifecycle:

- [ ] Prevention: which control was missing or failed?
- [ ] Detection: which signal existed but was missed, not collected, or not alerted on? How much earlier could we have known?
- [ ] Triage: did the alert reach the right person fast enough? Was the severity right?
- [ ] Response: did the playbook fit? Which steps were missing, wrong or slow?
- [ ] Access and tools: did responders have what they needed at the time?
- [ ] Communication: did the right people know at the right time?

Use "five whys" to get past the first answer to the systemic cause.

## 6. Good actions

Every action has one owner, one due date, and a tracking reference. Make them specific.

| Weak action | Strong action |
|---|---|
| Improve monitoring | Onboard VPN logs to the SIEM and enable the login-from-new-country rule, owner [X], due [date] |
| Train users | Run a 15-minute session on MFA fatigue for finance, owner [X], due [date], measured by the next phishing test |
| Be faster | Give on-call EDR isolation rights for laptops without approval, owner [X], due [date] |

## 7. Close the loop

- [ ] Record the review, the root causes and the actions (TPL-10).
- [ ] Track actions to closure; review progress after [30 days].
- [ ] Feed lessons into detections, playbooks, training and controls.
- [ ] Measure: P1 and P2 with a review held (target 100 percent), actions closed on time, repeat incidents with the same cause (target zero).

## 8. Review

Reviewed every 12 months.
