---
id: SOP-68
title: Rapid Exposure and Emergency Patch Management
owner: SOC Lead with the platform, vulnerability and IT teams
audience: SOC analysts, vulnerability management, platform and IT teams
review: Every 6 months
summary: How to shrink the window between a vulnerability becoming known and it being closed on internet-facing assets, because AI-driven attack frameworks now weaponise new CVEs within hours. This covers the emergency patch SLA, the internet-facing asset inventory, and virtual patching when a real patch is not yet possible.
---
## 1. Purpose

The strongest defence against machine-speed, AI-driven attacks is a short exposure window. Agentic frameworks can turn a freshly disclosed CVE into a working exploit within hours, long before a normal monthly patch cycle would reach it. This procedure sets how [ORGANISATION] closes exposure on internet-facing assets fast: who decides, how quickly, and what to do when a patch cannot be applied immediately. It complements SOP-30 (Critical Vulnerability and Zero-Day Response) by focusing on speed and the internet-facing edge, and SOP-60 (CTEM) by focusing on the emergency path rather than the continuous programme.

> NOTE: You cannot patch everything in hours. You can patch the internet-facing, exploitable things in hours, and that is what agentic attackers aim at first. This procedure is about that narrow, high-risk edge, not the whole estate.

## 2. Scope

Internet-facing and externally reachable assets of [ORGANISATION]: web applications, VPNs, gateways, email and remote-access services, exposed APIs and management interfaces, and any service reachable from the internet. Internal assets follow the normal patch cycle unless an active threat raises them.

## 3. Know your exposure before you need to

- [ ] Keep a current inventory of every internet-facing asset, its software and versions, and its owner.
- [ ] Record for each asset how it would be virtually patched (WAF, firewall, feature disable) if a real patch is not yet available.
- [ ] Subscribe to vendor and CVE feeds for the software you run (SOP-31), so disclosures reach you in minutes, not at the next review.
- [ ] Rehearse the emergency path, so the first time you use it is not during an incident.

## 4. The emergency patch SLA

| Asset exposure | Severity of the flaw | Target to close the exposure |
|---|---|---|
| Internet-facing | Critical, exploited or exploit public | Within hours (virtual patch at once, real patch same day) |
| Internet-facing | Critical, no known exploit yet | Within 24 to 48 hours |
| Internet-facing | High | Within the week |
| Internal, reachable if edge is breached | Critical, exploited | Within days, raised if the edge is at risk |

> WARNING: The clock starts at disclosure, not at the next scan. If you wait for the weekly scan to tell you, the attacker has already had the asset for days. Feed-driven disclosure plus a known internet-facing inventory is what makes hours possible.

## 5. Virtual patching, when a real patch is not ready

When a patch does not exist yet or cannot be applied immediately, reduce the exposure another way, at once:

1. Add a WAF or IDS rule that blocks the specific exploit pattern.
2. Restrict access: allow-list source IPs, put the service behind VPN or zero trust, or close the exposed port.
3. Disable the vulnerable feature or endpoint if the business can tolerate it.
4. Increase monitoring on the asset (SOP-69 behavioural rules) so an attempt is caught immediately.
5. Record the virtual patch as a temporary control with an expiry, and replace it with the real patch when available.

## 6. Decision and authority

- [ ] Name in advance who can authorise an emergency patch or a service being taken offline out of cycle, and their deputy.
- [ ] Give that person the authority to act within the SLA without waiting for a full change-approval cycle; use the emergency change path (SOP-17).
- [ ] If the business cannot accept the downtime, the same person owns the risk acceptance (TPL-24) and the compensating virtual patch.

## 7. When an attack is already in progress

If the SOC sees active exploitation (PB-47, PB-12), the emergency patch or virtual patch becomes part of containment, not a later step. Apply the virtual patch immediately to stop the current attack, then the real patch to close the exposure.

## 8. Records and metrics

- [ ] Record each emergency action: the CVE, the asset, when disclosed, when closed, and how (real or virtual patch).
- [ ] Track the exposure window (disclosure to closure) as a metric (GOV-08); the goal is to drive it down over time.

## 9. Review

Reviewed every 6 months, and after any incident where the exposure window was longer than the attacker needed.
