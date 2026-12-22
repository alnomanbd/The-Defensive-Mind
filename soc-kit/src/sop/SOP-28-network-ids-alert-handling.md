---
id: SOP-28
title: Network IDS Alert Handling
owner: SOC Lead
audience: L1 and L2 analysts
review: Every 12 months
summary: How to triage network intrusion detection alerts from Suricata and Zeek: confirm whether the traffic is real and successful, not just a signature match, and pivot to the hosts involved.
---
## 1. Purpose

Network intrusion detection (IDS) tools like Suricata and Zeek flag suspicious traffic. Many alerts are signature matches on traffic that failed or does not apply. This procedure separates real network threats from noise and ties a network alert back to the hosts and users involved.

## 2. Scope

Alerts from network IDS and network monitoring (Suricata signatures, Zeek metadata) for [ORGANISATION].

## 3. The two tools

| Tool | Gives you |
|---|---|
| Suricata | Signature-based alerts (known attack patterns, malware traffic, exploit attempts) |
| Zeek | Structured metadata about every connection (conn, dns, http, ssl logs), for context and hunting |

Use Suricata for "something matched a known-bad pattern" and Zeek to understand what actually happened around it.

## 4. Procedure

### 4.1 Triage

- [ ] What fired: the signature, the source, the destination, the direction.
- [ ] Inbound or outbound? Outbound to a bad destination from an internal host is often more serious.
- [ ] Did the traffic succeed? A blocked or reset connection matters less than a completed one.
- [ ] Is the destination or signature known noise (a scanner, a benign service misclassified)?

### 4.2 Add context with Zeek

Use Zeek metadata to answer:

- [ ] What was the full connection: duration, bytes, response?
- [ ] For HTTP, what was requested and what status came back?
- [ ] For DNS, what domain, and is it newly registered or suspicious?
- [ ] Has this source or destination appeared before?

### 4.3 Pivot to the host

A network alert names IPs; turn them into hosts and users.

- [ ] Which internal host is the IP, and who uses it?
- [ ] Check the host's endpoint telemetry for matching activity (EDR, Sysmon).
- [ ] An outbound alert from an internal host often means that host is compromised: investigate it.

### 4.4 Decide

| Finding | Action |
|---|---|
| Blocked or failed, external scanning | Low; confirm and close |
| Real inbound attack attempt | Scope and follow the matching playbook (web attack, exploit) |
| Outbound to command and control or exfiltration | Escalate; the internal host is likely compromised |
| Known benign service misclassified | Tune the signature (SOP-10) |

## 5. Common false positives

Signatures matching legitimate software updates, security scanners you own, benign protocols flagged by broad rules. Tune repeat false positives rather than closing them one by one.

## 6. Records

Record the alert, the context from Zeek, the host and user, the verdict, and any tuning.

## 7. Review

Reviewed every 12 months.
