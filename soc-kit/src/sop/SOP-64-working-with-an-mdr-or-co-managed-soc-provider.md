---
id: SOP-64
title: Working with an MDR or Co-Managed SOC Provider
owner: SOC Manager
audience: SOC manager, SOC lead, analysts
review: Every 12 months
summary: How to work well with a managed detection and response (MDR) or co-managed SOC provider: keep ownership and context in-house, agree who does what, and hold the provider to real quality.
---
## 1. Purpose

Many organisations use a managed detection and response (MDR) or co-managed SOC provider for coverage or depth they cannot staff. The partnership works only if you stay an engaged owner, not a passive recipient of alerts. This procedure sets how [ORGANISATION] works with a provider.

> NOTE: A provider is an extension of your team, not a replacement for having one. An MDR with no engaged owner on your side drifts into a stream of alerts nobody acts on. Keep ownership, context and the key decisions in-house.

## 2. Scope

Working with an MDR or co-managed SOC provider for [ORGANISATION].

## 3. Keep in-house whatever the provider does

- [ ] Ownership and accountability: the provider supports you; they are not responsible for your risk.
- [ ] Knowledge of your systems, crown jewels and business context.
- [ ] The decision to declare an incident and approve business-affecting containment (GOV-04).
- [ ] Relationships with IT, legal, HR and leadership.
- [ ] Reading and challenging the provider's alerts and reports.

## 4. Agree who does what

Write down the split clearly, so nothing falls between you.

| Task | You | Provider |
|---|---|---|
| Monitoring and triage | [ ] | [ ] |
| Investigation | [ ] | [ ] |
| Response actions | [ ] | [ ] |
| Approvals for business-affecting actions | Always you | Proposes |
| Threat intel and tuning | [ ] | [ ] |
| Reporting | [ ] | [ ] |

Fill in the split for your arrangement; the approval for business-affecting actions stays with you.

## 5. Give the provider what they need

- [ ] Context: asset lists, crown jewels, maintenance windows, normal patterns, so they cut false positives and do not miss real ones.
- [ ] Access scoped to what they need, monitored like any powerful access (SOP-16).
- [ ] A clear escalation path to your team for the things that need your decision.

## 6. Hold the provider to quality

- [ ] Agree response times (SLAs) in writing, per severity.
- [ ] Review their alerts and misses regularly; sample their closures.
- [ ] Run a test or purple team against them yearly; prove they detect, not just promise to.
- [ ] Keep your own copy of logs and detections, so you are not locked in and can leave if needed.

> WARNING: Do not outsource and forget. A provider you never review drifts: false positives you never see tuned, real misses you never catch. Review their quality, test their detection, and keep an engaged owner on your side, or you are paying for alerts nobody acts on.

## 7. Incidents with a provider

- [ ] Agree in advance how incidents are declared and handed over.
- [ ] You keep the incident lead role for anything that affects the business.
- [ ] The provider's findings feed your response; your team coordinates with IT, legal and leadership.

## 8. Review

Reviewed every 12 months, and when the arrangement changes.
