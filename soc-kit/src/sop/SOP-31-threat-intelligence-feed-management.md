---
id: SOP-31
title: Threat Intelligence Feed Management
owner: Threat Intelligence Analyst
audience: L2 and L3 analysts, SOC manager
review: Every 12 months
summary: How to choose, onboard, score and retire threat intelligence feeds, so the SOC gets useful, trusted intel without flooding its lists with noise and false positives.
---
## 1. Purpose

Threat feeds can add huge value or huge noise. Downloading every feed and pushing it all to the blocklist causes outages and buries real signal. This procedure keeps feeds few, scored and useful, tied to what the SOC actually needs to know.

> WARNING: Never push an unvetted feed straight to the firewall blocklist. Feeds contain false positives, expired indicators and shared infrastructure (cloud IPs you also use). Load a new feed as a watchlist first, see what it hits, and promote only vetted indicators to blocking.

## 2. Scope

Threat intelligence feeds and sources used by the SOC of [ORGANISATION].

## 3. Choose feeds by requirement

- [ ] Start from the SOC's intelligence requirements (what do we need to know?), not from what is available.
- [ ] Prefer sources relevant to your sector, geography and technology.
- [ ] Mix types: indicators (IPs, domains, hashes), and higher-value context (campaigns, techniques).
- [ ] Do not collect a feed you will not use in a detection, enrichment or block.

## 4. Onboard a feed

1. Bring the feed in as a watchlist (alerting), not a blocklist.
2. Tag each indicator with its source and confidence.
3. Let it run for a period and see what it hits.
4. Review the hits: are they real, or false positives?

## 5. Score sources

- [ ] Rate each source for accuracy over time: does it produce false positives?
- [ ] Give trusted, specific sources higher confidence than broad automated feeds.
- [ ] Require higher confidence to block than to watch.
- [ ] Drop sources that repeatedly cause false positives; a noisy feed is worse than none.

## 6. Promote, demote, retire

| Action | When |
|---|---|
| Promote to blocking | A source and indicator are high-confidence and low false-positive |
| Keep as watchlist | Medium confidence, or dual-use indicators |
| Enrich-only | Low confidence or context-only |
| Retire a feed | It adds noise, duplicates another, or is no longer relevant |

## 7. Keep lists healthy

- [ ] Expire indicators on a schedule (SOP-32); feeds without expiry bloat and rot.
- [ ] Review feed value quarterly; drop feeds that produce no real detections.
- [ ] Measure: real detections from feeds versus false positives.

## 8. Records

Keep a current list of feeds: source, type, confidence, how it is applied (block, watch, enrich), and the last review.

## 9. Review

Reviewed every 12 months.
