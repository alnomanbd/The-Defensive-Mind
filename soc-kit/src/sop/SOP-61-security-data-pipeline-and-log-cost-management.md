---
id: SOP-61
title: Security Data Pipeline and Log Cost Management
owner: SOC Engineer
audience: SOC engineers, SOC manager
review: Every 12 months
summary: How to manage security data as a pipeline: route, filter, normalise and tier logs so you keep the detection value while controlling cost and avoiding lock-in, using a common schema and a data lake where it helps.
---
## 1. Purpose

Sending every log to an expensive SIEM is how security bills explode and real signal gets buried. A security data pipeline routes, filters, normalises and tiers data before and around the SIEM, so you keep what you need for detection and investigation while controlling cost. This procedure manages that pipeline.

> NOTE: More data is not more security. Beyond a point, extra volume mostly adds cost and noise, and buries the signal. The goal is the right data, parsed and in the right tier, not the most data.

## 2. Scope

The security data pipeline and log cost management for [ORGANISATION]: collection, routing, filtering, normalisation, tiering and retention.

## 3. The idea

Instead of "everything into the SIEM", data flows through a pipeline that decides, per source, what goes where:

```
Sources -> pipeline (filter, parse, normalise, route)
  -> hot tier (SIEM, fast search) for detection
  -> cheap storage or data lake for the rest and for retention
```

## 4. Control what goes to the expensive tier

- [ ] Filter at the source: drop debug and purely informational events you will never query.
- [ ] Route high-value, detection-relevant data to the hot SIEM tier.
- [ ] Route bulk and rarely-queried data to cheaper storage or a data lake.
- [ ] Review which sources actually feed detections; downsample or reroute ones that feed none.

## 5. Normalise with a common schema

- [ ] Normalise data to a common schema (for example OCSF, the Open Cybersecurity Schema Framework) so detections and queries are portable.
- [ ] A common schema reduces lock-in: you can change SIEM or query across tools without rewriting everything.
- [ ] It also makes cross-source correlation easier.

## 6. Tiering and retention

| Tier | Use | Retention |
|---|---|---|
| Hot (SIEM, fast search) | Active detection and investigation | Short (for example 30 to 90 days) |
| Warm or data lake | Retrospective search, hunting, retention duties | Longer, cheaper |
| Cold archive | Legal and compliance retention | As required, cheapest |

Set retention per GOV-07; balance cost against the ability to investigate slow attacks.

## 7. Watch cost and volume

- [ ] Monitor ingest volume as a number; a sudden rise is a misconfiguration or an attack.
- [ ] Track cost per source; challenge high-cost, low-value sources.
- [ ] Review the pipeline regularly as sources and needs change.

## 8. Do not lose detection value

- [ ] Before filtering or rerouting a source, confirm no detection depends on what you are dropping.
- [ ] Keep enough in the hot tier to detect and investigate in real time.
- [ ] Make sure data in the lake is still searchable for hunting and retrospective investigation.

## 9. Review

Reviewed every 12 months.
