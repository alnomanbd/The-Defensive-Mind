---
id: SOP-69
title: Behavioural and Velocity-Based Detection for Automated Attacks
owner: SOC Lead with detection engineering
audience: Detection engineers, L2 and L3 analysts
review: Every 6 months
summary: How to detect AI-driven and automated attacks by their behaviour and tempo rather than by indicators, because agentic frameworks change source, payload and tooling cheaply but cannot hide that one source does, in minutes, what a human would take hours or days to do.
---
## 1. Purpose

Indicator-based detection (a known-bad IP, hash or domain) goes stale fast against automated and AI-driven attacks, because the framework rotates those cheaply. What it cannot easily hide is tempo and breadth: a single source running many tools or techniques against one asset in minutes, or exploiting a CVE within hours of disclosure. This procedure sets how [ORGANISATION] builds and tunes detections that fire on that behaviour, across the SIEM query languages the handbook uses.

> NOTE: The target is velocity, not a payload. Ask of every candidate rule: would this still fire if the attacker changed their IP, their tool and their payload but kept the same speed and breadth? If yes, it is a behavioural rule worth keeping.

## 2. Scope

Detection logic for automated and agentic attacks on [ORGANISATION] assets, chiefly internet-facing ones. These rules sit alongside, not instead of, the existing detections; they add the behavioural layer.

## 3. The behaviours to detect

| Behaviour | Why it signals automation |
|---|---|
| Many distinct techniques or tools from one source in a short window | A human does not scan, fuzz and exploit in the same five minutes |
| Recon immediately followed by a targeted exploit from the same source | Automation chains the steps with no human pause |
| Exploitation attempt within hours of a CVE disclosure | Only automation reacts to disclosure that fast |
| Request bursts paced evenly just under the rate limit | A noise governor pacing requests, not human browsing |
| An authenticated action from a source that was scanning moments earlier | The framework pivoted from recon to valid access |
| The same tempo against many assets in parallel | One operator, many targets at once |

## 4. Building a velocity rule

A velocity rule counts distinct actions from one actor over a time window and fires above a threshold. The pattern is the same in every query language: group by source, count distinct techniques or endpoints, over a short bin, with a threshold.

```splunk
| tstats count where index=web by src_ip, uri_path, _time span=5m
| stats dc(uri_path) as distinct_paths, count as hits by src_ip, _time
| where distinct_paths > 50 and hits > 300
| sort - distinct_paths
```

```kql
// Microsoft Sentinel: many distinct URIs from one source in 5 minutes
let window = 5m;
WebRequests
| summarize distinct_paths = dcount(UriPath), hits = count() by SrcIp, bin(TimeGenerated, window)
| where distinct_paths > 50 and hits > 300
| sort by distinct_paths desc
```

```aql
/* IBM QRadar AQL: distinct destination services probed by one source */
SELECT sourceip, COUNT(*) AS hits, UNIQUECOUNT(destinationport) AS ports
FROM events
WHERE category IN (6054, 6055)
GROUP BY sourceip
HAVING hits > 300 AND ports > 50
LAST 5 MINUTES
```

```sql
-- Elastic / OpenSearch ES|QL style: burst of distinct endpoints per source
FROM web-*
| STATS distinct_paths = COUNT_DISTINCT(url.path), hits = COUNT(*) BY source.ip, bucket = BUCKET(@timestamp, 5 minute)
| WHERE distinct_paths > 50 AND hits > 300
```

> TIP: Tune the thresholds to your own baseline. Run the rule in report-only mode first, look at the top sources on a normal day (scanners, search engine bots, your own monitoring), allow-list the known-good, then set the threshold above normal and below attack tempo.

## 5. A fast-exploit rule (CVE weaponised quickly)

Correlate your threat-intel feed of newly disclosed CVEs with exploitation attempts against your assets, and fire when an attempt lands within hours of disclosure.

```sigma
title: Exploit Attempt Against Recently Disclosed CVE
status: experimental
logsource:
  category: webserver
detection:
  selection:
    cs-uri-query|contains:
      - '${jndi:'
      - '/../../../'
      - 'cmd='
  timeframe_context: cve_disclosed_within_24h
  condition: selection
level: high
falsepositives:
  - Security scanners you run yourself (allow-list their source)
```

> NOTE: The Sigma rule above is a skeleton. The real signal is the join between "this exploit pattern" and "this CVE was disclosed in the last 24 to 48 hours". Keep a lookup of recent CVE disclosures (fed from SOP-31) and enrich web and IDS events against it.

## 6. Reduce the false positives

- [ ] Allow-list your own scanners, BAS tooling (SOP-59), uptime monitors and known good bots by source and user agent.
- [ ] Separate benign high volume (a CDN, a busy API client) from attack tempo by looking at breadth of distinct techniques, not just raw count.
- [ ] Use risk-based alerting (SOP-54): let one velocity signal raise risk, and alert when several signals stack on the same source.

## 7. From detection to response

A velocity or fast-exploit rule firing feeds PB-47 (Autonomous and Agentic Attack). Where the behaviour is high-confidence, wire it to a machine-speed auto-containment action (SOP-71), because a human may not react fast enough.

## 8. Records and review

- [ ] Document each behavioural rule (TPL-22): what it detects, its thresholds, and its known false positives.
- [ ] Review thresholds every 6 months and after any automated attack, since both your baseline and attacker tempo change.
