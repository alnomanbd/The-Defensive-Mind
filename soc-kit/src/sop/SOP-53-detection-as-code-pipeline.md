---
id: SOP-53
title: Detection as Code Pipeline
owner: Detection Engineer (L3)
audience: Detection engineers, SOC engineers
review: Every 12 months
summary: How to manage detections like software: in version control, tested in a pipeline, and deployed in a controlled way, so detections are reliable, reviewed and reversible.
---
## 1. Purpose

Detection as code treats detection rules like software: written in a repository, reviewed, tested automatically, and deployed through a pipeline. This procedure sets up that pipeline so the SOC's detections are consistent, tested, tracked and reversible, instead of hand-edited in a console where mistakes go unseen.

## 2. Scope

Managing the SOC's detections as code for [ORGANISATION], across the SIEM and other platforms.

## 3. Why detection as code

| Hand-edited in the console | Detection as code |
|---|---|
| Changes untracked, no review | Every change reviewed and versioned |
| No automated testing | Tests run before deployment |
| Hard to roll back | Roll back to any version |
| Coverage unclear | Coverage visible from the repository |
| Knowledge in one person | Shared, documented |

## 4. The pipeline

```
Write rule (Sigma or native) -> commit to git -> pull request and review
  -> CI tests (syntax, fires on sample, no obvious false positives)
  -> deploy to log-only -> promote to alerting -> monitor
```

## 5. Setting it up

- [ ] Keep detections in a version-controlled repository, ideally in a portable format (Sigma) plus any native rules.
- [ ] Require review (a pull request) before a change goes live.
- [ ] Add CI tests: syntax validation, that the rule fires on a known-bad sample, and a check against benign sample data.
- [ ] Deploy through the pipeline to log-only first, then to alerting after the false-positive check (SOP-13).
- [ ] Store each rule's metadata: owner, ATT&CK mapping, severity, review date.

## 6. Testing in the pipeline

| Test | Checks |
|---|---|
| Syntax and schema | The rule is valid for the target platform |
| True positive | It fires on a known-bad sample log or an Atomic Red Team result |
| False positive | It stays quiet against a set of benign sample logs |
| Metadata | It has an owner, ATT&CK tags, severity and a review date |

A rule that fails a test does not deploy.

## 7. Deployment and rollback

- [ ] Deploy in a controlled way (not all at once to production), log-only before alerting.
- [ ] Keep the ability to roll back any rule to a previous version.
- [ ] Record each deployment (what, when, who), tied to change management (SOP-17).

## 8. Benefits to hold onto

- [ ] Coverage is visible and mapped to ATT&CK from the repository.
- [ ] Changes are safe: reviewed, tested, reversible.
- [ ] Detections are portable across platforms through Sigma.
- [ ] No single point of knowledge; the repository is the source of truth.

## 9. Review

Reviewed every 12 months.
