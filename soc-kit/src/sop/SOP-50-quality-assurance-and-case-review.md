---
id: SOP-50
title: Quality Assurance and Case Review
owner: SOC Manager
audience: SOC manager, shift leads, L2 and L3
review: Every 12 months
summary: How to review a sample of closed cases to keep quality and consistency high, and to coach, not to blame, so the SOC gets better and analysts are not treated as suspects.
---
## 1. Purpose

Alerts closed wrongly are invisible failures: a real incident closed as a false positive leaves the attacker inside, and nobody knows. This procedure reviews a sample of closed cases to keep verdicts, notes and actions consistent and correct, and uses the findings to coach and improve, never to blame.

> NOTE: Quality review is about the work, not the worker. Its purpose is to catch wrong verdicts and improve consistency, and to find process and training gaps, not to grade individuals. The moment it feels like surveillance, people rush and hide, and quality drops.

## 2. Scope

Review of closed alerts and cases for [ORGANISATION].

## 3. What to sample

- [ ] A regular random sample of closed cases across analysts and shifts.
- [ ] A higher share of closures marked false positive or benign (where a wrong close hides a real incident).
- [ ] Any closure of a high-severity alert.
- [ ] New analysts' cases more often while they are learning.

## 4. What to check

| Area | Question |
|---|---|
| Verdict | Was the true or false positive call correct, with evidence? |
| Severity | Was the severity right (GOV-03)? |
| Notes | Can another analyst understand what was done and why? |
| Investigation | Were the obvious pivots and checks done? |
| Escalation | Was it escalated when it should have been, and not when it should not? |
| Actions | Were the right actions taken, with approvals (GOV-04)? |
| Timeliness | Was it handled within SLA? |

## 5. The review

1. Pull the sample on a regular cadence (for example weekly).
2. Review each against the checklist.
3. Note strengths and issues; separate a one-off slip from a pattern.
4. Give feedback to the analyst privately, as coaching.
5. Spot systemic issues: a confusing playbook, a noisy rule, a training gap.

## 6. Acting on findings

| Finding | Action |
|---|---|
| A wrong verdict on a real incident | Reopen and work it; find why it was missed |
| A pattern of the same mistake | Training or a clearer procedure, not blame |
| A confusing or wrong playbook | Fix the playbook (SOP-48) |
| A noisy rule causing rushed closes | Tune the rule (SOP-10) |

## 7. Measuring quality

- [ ] Track the share of sampled cases that were handled correctly.
- [ ] Track reopened cases and missed incidents found in review.
- [ ] Use trends to guide training and process fixes, not to rank people.

## 8. Culture

- [ ] Feedback is private, specific and kind.
- [ ] Celebrate good work found in review, not only problems.
- [ ] Treat a missed incident as a system to fix, in the blameless spirit of the post-incident review (SOP-44).

## 9. Review

Reviewed every 12 months.
