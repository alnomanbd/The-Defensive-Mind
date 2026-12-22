---
id: SOP-49
title: SOC Business Continuity
owner: SOC Manager
audience: SOC manager, SOC engineers, analysts
review: Every 12 months, and after any major outage
summary: How the SOC keeps watching when its own tools fail: the SIEM is down, the EDR console is unreachable, or the network is cut. Monitoring must not stop just because a tool did.
---
## 1. Purpose

The SOC depends on its own tools, and those tools fail: the SIEM goes down, a console is unreachable, the internet is cut, or the SOC's own systems are the ones under attack. This procedure keeps the SOC able to detect and respond during such an outage, so there is no silent blind window.

> WARNING: When the SIEM or EDR is down, the SOC is blind exactly when an attacker might be causing the outage. Treat a failure of the SOC's own tooling as a possible security event, not just an IT problem, until shown otherwise, and keep watching by other means.

## 2. Scope

Continuity of SOC monitoring and response during failures of the SOC's own tools or infrastructure, for [ORGANISATION].

## 3. Know your dependencies

- [ ] List the SOC's critical tools and what each depends on (power, network, cloud, credentials).
- [ ] Know the single points of failure and the fallback for each.
- [ ] Keep contacts and runbooks available offline, not only inside the tools that might be down.

## 4. Fallbacks by failure

| Failure | Keep working by |
|---|---|
| SIEM down | Watch key sources directly (EDR console, cloud consoles, firewall); preserve logs so nothing is lost for later; prioritise the most critical systems |
| EDR console down | Use the SIEM and network signals; coordinate host actions with IT directly |
| Network or internet cut | Switch to out-of-band communication (phones, personal devices); work from what is reachable |
| Case system down | Track incidents on a simple shared document or paper; move them into the system later |
| The SOC's own tools attacked | Treat as an incident; isolate and rebuild affected tooling; watch by other means meanwhile |

## 5. During an outage

- [ ] Declare it: tell the team and leadership the SOC is degraded and how.
- [ ] Keep watching the most critical systems by whatever means remain.
- [ ] Preserve logs and data so the gap can be investigated later.
- [ ] Record what was happening and what was missed, so you can catch up when tools return.
- [ ] Decide whether the outage itself is a security event.

## 6. Recovery

- [ ] Restore the tool (patch, failover, rebuild); follow SIEM maintenance (SOP-15) for the SIEM.
- [ ] Confirm data is flowing and complete again.
- [ ] Investigate the gap: what happened while you were blind?
- [ ] Record the outage and its cause; fix the root cause.

## 7. Prepare in advance

- [ ] Keep offline copies of contacts, the escalation matrix and key runbooks.
- [ ] Have an out-of-band communication plan ready (GOV-04).
- [ ] Back up SOC tool configuration and detections, protected from a tool compromise (SOP-15).
- [ ] Test the fallbacks; a continuity plan never tested is a hope.

## 8. Review

Reviewed every 12 months and after any major outage.
