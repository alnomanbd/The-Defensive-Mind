---
id: SOP-43
title: Incident Communication and Stakeholder Updates
owner: Incident Lead
audience: Incident leads, SOC manager, CISO office
review: Every 12 months
summary: Who to tell during an incident, how often, and in what words, so leaders are not surprised, teams do not duplicate work, and nobody speaks out of turn.
---
## 1. Purpose

Poor communication turns a small incident into a big one: leaders surprised, teams working at cross purposes, customers hearing it from the news. This procedure sets a clear communication rhythm and clear ownership of who says what, so the message is accurate, timely and controlled.

## 2. Scope

Internal and external communication during incidents at [ORGANISATION]. Who may speak externally is set here and in GOV-04.

## 3. The communication rhythm

| Audience | P1 | P2 | Channel | Format |
|---|---|---|---|---|
| Incident team | Continuous | Continuous | Bridge and incident channel | Live |
| CISO and IT leadership | Every hour | Every 4 hours | Sitrep | Situation report (TPL-11) |
| Executives | Every few hours or at milestones | Daily if needed | Briefing by the CISO | Bottom line plus decisions |
| All staff | When they must act | Rarely | Email or intranet from communications | Short, action first |
| Customers and partners | Legal and communications decide | | Agreed statement | Reviewed by legal |
| Regulators | As law requires | | Formal notification | Legal leads |

## 4. The five-point update

Every update, written or spoken, uses this shape so it is clear and consistent:

```
1. What happened, in one or two factual sentences.
2. What is affected: systems, users, data (confirmed / suspected / unknown).
3. Is it ongoing: yes / no / unknown.
4. What we have done so far.
5. What we need, from whom, by when; and the time of the next update.
```

## 5. Rules

- [ ] Facts only. No speculation ("probably Russian hackers"), no blame.
- [ ] One voice: updates go through the incident lead or the communications liaison, not ad hoc.
- [ ] Mark confidence: say what is confirmed versus suspected.
- [ ] Keep to the rhythm: a promised update at a stated time, even if it is "no change".
- [ ] Protect sensitive detail: not every audience needs the technical specifics.

> WARNING: Only authorised people speak externally. Staff, including responders, must not post about the incident on social media or tell customers or press. Route all external communication through communications and legal. An uncontrolled external message can breach legal duties and make the incident worse.

## 6. Out-of-band communication

If the attacker may be inside email or chat (identity or mailbox compromise), move the response to a pre-agreed out-of-band channel and do not discuss the incident where the attacker might read it (GOV-04).

## 7. External and regulatory

- [ ] The SOC alerts the CISO, legal and privacy immediately when personal, payment or health data may be involved; deadlines may be running (GOV-06).
- [ ] Legal decides on regulator and customer notification; the SOC provides facts.
- [ ] Communications owns the message to customers, press and staff.

## 8. Records

Keep every situation report and external statement with the incident record.

## 9. Review

Reviewed every 12 months.
