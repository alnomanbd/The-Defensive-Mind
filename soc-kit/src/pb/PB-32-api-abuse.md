---
id: PB-32
title: API Abuse
owner: SOC Lead
audience: SOC analyst (L2), application and API teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker abuses an application programming interface (API): scraping data, brute-forcing, abusing broken authorisation, or exhausting it, often without triggering traditional web defences.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-32 |
| **Default severity** | Medium to High depending on data reached and whether authorisation was broken |
| **Escalate to Critical when** | Sensitive data is extracted at scale, or broken authorisation exposes other users' data |
| **MITRE ATT&CK** | T1190 Exploit Public-Facing Application, T1106 Native API, T1530 Data from Cloud Storage, T1499 Endpoint Denial of Service |
| **Typical alerts** | A spike in API requests from one client or token, enumeration of IDs (object references), many 401/403 then a 200, data scraping volume, rate-limit breaches |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

APIs are a growing attack surface and often less protected than web pages. Abuse includes scraping data at scale, brute-forcing tokens, exploiting broken object-level authorisation (accessing other users' data by changing an ID), and exhausting the API. Many of these do not trip traditional web application firewalls. Success for the defender: the abuse is identified and stopped, what data was reached is assessed, and the authorisation or rate-limiting flaw is fixed.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| A spike in API requests from one client, token or IP | API gateway, app logs |
| Enumeration of object IDs | App logs (sequential or many distinct IDs) |
| Many 401/403 then a 200 | API logs (authorisation probing that succeeded) |
| High-volume data retrieval | API gateway, egress |
| Rate-limit breaches | API gateway |

**False positives:** a legitimate heavy integration, a partner's bulk job, a misbehaving client retrying.

## 3. Triage (first 15 to 30 minutes)

- [ ] Which API and endpoint, and which client or token?
- [ ] Is it a known integration, or unexpected?
- [ ] What is the pattern: scraping, enumeration, brute force, exhaustion?
- [ ] Did any request succeed in reaching data it should not (broken authorisation)?

Decision: legitimate integration, tune; abuse reaching data, High; sensitive data at scale or broken authorisation, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What did the client access? | API logs: endpoints, objects, volume |
| Was authorisation broken? | Did it reach other users' or tenants' data by changing IDs? |
| Whose token or key is it? | The credential used, and whether it is stolen |
| How much data left? | Response sizes and volume |

## 5. Containment

| Action | Owner |
|:---|:---|
| Revoke or rate-limit the abusing token or client | API team, SOC |
| Block the source | SOC |
| For broken authorisation, disable the affected endpoint until fixed | App owner |

## 6. Eradication and recovery

- [ ] Fix the root cause: broken object-level authorisation, missing rate limits, weak authentication.
- [ ] Rotate any compromised tokens or keys.
- [ ] Add API-specific monitoring and rate limiting.
- [ ] Assess and, if needed, report data exposure.
- [ ] Monitor for 30 days.

## 7. Communication

App owner and API team; CISO, legal and privacy if sensitive or other users' data was exposed.

## 8. Evidence to keep

API logs showing the abuse, the client or token, the data reached, and the volume.

## 9. Lessons learned

Was the API authorising every request properly and rate-limited? Is API traffic monitored like web traffic? Detections to add: per-token request spikes, ID enumeration, authorisation probing, data-volume anomalies.
