---
id: SOP-33
title: Threat Advisory and Flash Reports
owner: Threat Intelligence Analyst
audience: L2 and L3 analysts, SOC manager, stakeholders
review: Every 12 months
summary: How to turn a significant threat into a short, actionable advisory for the SOC and stakeholders, so people know what it is, whether it affects you, and what to do, fast.
---
## 1. Purpose

When a significant threat appears (a major vulnerability, an active campaign against your sector, a new technique), people need a clear, short answer: what is it, does it affect us, what do we do. This procedure produces advisories that drive action instead of adding to the noise.

> NOTE: A threat advisory is judged by whether someone acts on it, not by how much it contains. Keep it short, relevant and action-oriented. A long report nobody reads protects nobody.

## 2. Scope

Threat advisories and flash reports produced by the SOC of [ORGANISATION] for internal audiences.

## 3. When to issue one

| Trigger | Report type |
|---|---|
| A critical or actively exploited vulnerability in software you run | Flash (urgent) |
| An active campaign targeting your sector | Advisory |
| A new technique or threat relevant to your risk | Advisory |
| A major public breach with lessons for you | Advisory |

A flash report is urgent and short, sent fast. An advisory is more considered and can wait for a regular cadence.

## 4. What an advisory contains

Keep it to one page. A simple structure:

| Section | Content |
|---|---|
| Summary | One or two sentences: what it is and why it matters to us |
| Affects us? | Which of our systems, users or data are exposed, or "no known exposure" |
| What is happening | The threat, briefly, in plain language |
| Indicators | The IOCs and techniques, for detection and blocking |
| What to do | Clear actions, with owners: patch, detect, block, watch, inform |
| References | Trusted sources for more detail |

## 5. Procedure

1. Confirm the threat from trusted sources; do not relay rumour.
2. Assess whether and how it affects [ORGANISATION].
3. Write the advisory to the structure above, short and action-first.
4. Decide the audience: SOC only, IT and owners, leadership, or all staff.
5. Send it through the agreed channel; for a flash, use the fastest reliable one.
6. Track the actions it recommends to closure where they matter.

## 6. Tailor to the audience

- [ ] SOC and IT: technical detail, indicators, detections.
- [ ] Leadership: bottom line, exposure, and decisions needed, no jargon.
- [ ] All staff: only when they must act (a password reset, a thing to watch for), in plain words.

## 7. Records

Keep issued advisories and flashes, their audience, and the actions they drove.

## 8. Review

Reviewed every 12 months.
