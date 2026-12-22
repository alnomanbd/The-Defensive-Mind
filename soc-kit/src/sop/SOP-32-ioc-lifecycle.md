---
id: SOP-32
title: IOC Lifecycle
owner: Threat Intelligence Analyst
audience: L2 and L3 analysts
review: Every 12 months
summary: How an indicator of compromise (IOC) is added, applied, swept across history, and expired, so the SOC's indicator lists stay small, current and trusted.
---
## 1. Purpose

An indicator of compromise (IOC) is an IP, domain, hash or similar artefact linked to an attack. This procedure manages each IOC through its life, from adding it with context, through sweeping history for past hits, to expiring it, so the lists stay useful and do not rot into noise.

> NOTE: A single IP or hash is the weakest, most fleeting detection; the attacker changes it in seconds. Use IOCs for fast blocking, enrichment and retrospective sweeps, but invest most in detecting behaviour, which catches the next attack too.

## 2. Scope

Managing IOCs for the SOC of [ORGANISATION] in the SIEM, EDR, threat intel platform and block lists.

## 3. Adding an IOC

Store every IOC with the context needed to use and expire it.

| Field | Why |
|---|---|
| Value and type | The indicator itself |
| Source and confidence | How much to trust it |
| First and last seen | The basis for expiry |
| Context | Malware family, campaign, or incident it ties to |
| Action | Block, watch, or enrich-only |
| Expiry or review date | When to remove or recheck |

## 4. Deciding block, watch or enrich

| Put it on the... | When |
|---|---|
| Blocklist | High confidence, low false-positive risk, acceptable blast radius |
| Watchlist | Medium confidence, or a shared or dual-use indicator |
| Enrich-only | Low confidence or context-only |

## 5. Retrospective sweep

A new IOC is also a question about the past.

- [ ] When you add an IOC, search the last 30 to 90 days of logs for past hits.
- [ ] A historical hit may reveal an intrusion that started weeks ago; investigate it.
- [ ] Record the sweep result with the IOC.

## 6. Expiry

IOCs rot: an IP that was command-and-control last month may be a normal cloud host now.

| Type | Typical expiry (tune to your sources) |
|---|---|
| IP address | Short, 30 to 90 days, unless re-confirmed |
| Domain | Medium; recheck, domains get reassigned |
| URL | Short; URLs change constantly |
| File hash | Long or permanent; a hash is a specific file |
| Host artefact (registry, mutex) | Long; tied to malware behaviour |

- [ ] Set an expiry when adding, based on type and source.
- [ ] Expire automatically; review before removing high-value indicators.
- [ ] Re-confirm to extend, rather than keeping forever by default.

## 7. Keep lists small and trusted

- [ ] Vet before blocking.
- [ ] Expire aggressively.
- [ ] Prefer behavioural detections over chasing indicators.
- [ ] Measure real detections versus false positives from IOCs.

## 8. Review

Reviewed every 12 months.
