---
id: SOP-27
title: Firewall, WAF and Proxy Block Requests
owner: SOC Lead
audience: L1 and L2 analysts, network team
review: Every 12 months
summary: How to request and apply a block at the firewall, web application firewall (WAF) or proxy, safely and reversibly, without taking out your own business along with the attacker.
---
## 1. Purpose

Blocking a malicious source is a common, fast containment step. Done carelessly, it also blocks partners, staff or your own services. This procedure makes blocks deliberate, scoped, time-limited and recorded, so they stop the threat without causing an outage.

> WARNING: A block is a change with real blast radius. Blocking a shared carrier-grade NAT range, a cloud provider range you also use, or a partner can cause an outage worse than the threat. Check what else lives behind an address before you block it.

## 2. Scope

Requests to block or allow traffic at the firewall, WAF or web proxy for [ORGANISATION].

## 3. Before requesting a block

- [ ] Confirm the indicator is malicious and worth blocking (not low-confidence feed noise).
- [ ] Check what else uses the address or range: is it shared, a partner, a cloud provider, your own?
- [ ] Decide the right place to block: firewall (network), WAF (web attacks), proxy (outbound), or the CDN.
- [ ] Decide the scope: a single IP, a range, a domain, a URL pattern.

## 4. Procedure

### 4.1 Request

1. Record the block request: the indicator, why, the scope, the place, and a time limit. Use the Firewall or Block Request template where available.
2. Get the approval appropriate to the blast radius (a single malicious IP is routine; a wide range needs more care).

### 4.2 Apply

1. Apply the block at the chosen control, time-limited by default.
2. Prefer a time-limited block over a permanent one; attackers rotate, and permanent blocklists rot and cause false positives.
3. Confirm the block is in effect and has not broken a legitimate path.

### 4.3 Verify and watch

- [ ] Confirm the malicious traffic is stopped.
- [ ] Watch for collateral damage: legitimate users or services affected.
- [ ] If something breaks, be ready to remove the block quickly.

### 4.4 Expire or review

- [ ] Let time-limited blocks expire automatically.
- [ ] Review long-standing blocks; remove ones no longer needed.
- [ ] Permanent blocks need a periodic review so the list stays current.

## 5. Emergency blocks

During an active incident, a block may be applied immediately to stop harm. Record it straight after with the reason and who authorised it, and set a review time.

## 6. Records

Record each block: indicator, scope, place, reason, approver, time applied, and expiry or review date.

## 7. Review

Reviewed every 12 months.
