---
id: SOP-42
title: Major Incident and War Room
owner: Incident Lead
audience: Incident leads, SOC manager, L3, and everyone who joins a major incident
review: Every 12 months, and after any major incident
summary: How to run a major (P1) incident: declare it, stand up a coordinated response (the war room), assign roles, keep the timeline, and drive it to resolution without chaos.
---
## 1. Purpose

A major incident needs coordination, not just technical work. Without structure, people duplicate effort, decisions stall, and leadership is left in the dark. This procedure sets how [ORGANISATION] runs a major incident: one lead, clear roles, a single source of truth, and a steady rhythm.

## 2. Scope

P1 incidents, and any incident declared major, for [ORGANISATION].

## 3. Declare and stand up

1. Declare the major incident and set severity (GOV-03).
2. Name an **incident lead** who coordinates (and does not also try to do the hands-on analysis).
3. Open the war room: a bridge or channel where the response is coordinated, plus an out-of-band channel if the attacker may be watching (GOV-04).
4. Pull in the right people (GOV-04): SOC, IT, the system owner, and the CISO for a P1.

> NOTE: The incident lead coordinates; they do not grab a keyboard. Their job is to keep the response organised, make and record decisions, and keep leadership informed. Analysts investigate; the lead runs the incident.

## 4. Roles in the war room

| Role | Does |
|---|---|
| Incident lead | Coordinates, makes and records decisions, owns the response |
| Investigators (L2, L3) | Scope, analyse, contain, under the lead's direction |
| Scribe | Keeps the timeline and decision log (TPL-09) so nothing is lost |
| Communications liaison | Updates leadership and stakeholders (SOP-43) |
| Owners (IT, cloud, identity) | Carry out approved actions on their systems |

In a small team one person wears several hats, but the lead and the scribe roles should be filled even then.

## 5. Running the incident

- [ ] Work the response: scope, contain, eradicate, recover (GOV-06), with the lead coordinating.
- [ ] Keep one source of truth: the case and its timeline, updated as things happen.
- [ ] Make decisions explicitly and record them with who approved and why.
- [ ] Approve business-affecting actions per GOV-04.
- [ ] Keep a steady update rhythm to leadership (SOP-43), with facts not speculation.

## 6. Looking after people

- [ ] Rotate people on a long incident; tired responders make mistakes.
- [ ] Bring in food and breaks for extended war rooms.
- [ ] Protect responders from constant interruptions by routing questions through the lead.

## 7. Standing down

1. Confirm the incident is contained and recovered, and the entry is closed.
2. Stand down the war room; move remaining work to normal tracking.
3. Schedule the post-incident review (SOP-44).
4. Thank the team.

## 8. Records

The timeline and decision log (TPL-09), the situation reports (TPL-11), and the final incident report (TPL-08).

## 9. Review

Reviewed every 12 months and after any major incident.
