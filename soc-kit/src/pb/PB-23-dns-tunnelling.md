---
id: PB-23
title: DNS Tunnelling
owner: SOC Lead
audience: SOC analyst (L2/L3)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker smuggles data or command-and-control through DNS queries, a channel many defences do not inspect, using long, high-entropy subdomains to one domain.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-23 |
| **Default severity** | High; it is usually active C2 or exfiltration |
| **Escalate to Critical when** | It carries data exfiltration of sensitive data, or C2 for a serious intrusion |
| **MITRE ATT&CK** | T1071.004 DNS, T1048.003 Exfiltration Over Unencrypted Non-C2 Protocol, T1572 Protocol Tunneling |
| **Typical alerts** | Many long, high-entropy subdomains to one parent domain, a high volume of TXT or NULL queries, DNS to an unusual resolver, a spike in DNS from one host |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

DNS tunnelling hides data or command-and-control inside DNS queries, because DNS is often allowed out and not inspected. The attacker encodes information into long subdomains of a domain they control. It is used for stealthy C2 and for exfiltration. Success for the defender: the tunnelling host and domain are found and blocked, and what was carried (C2 or data) is assessed.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Many long, high-entropy subdomains to one parent domain | DNS logs, Zeek |
| High volume of TXT or NULL record queries | DNS logs |
| A single host generating unusual DNS volume | DNS logs |
| DNS to an unusual external resolver | DNS, firewall |

**False positives:** some content delivery networks and security products use long DNS labels; antivirus and telemetry can be chatty.

## 3. Triage (first 15 to 30 minutes)

- [ ] Which host and which parent domain?
- [ ] Does the pattern match tunnelling (long, random labels; high volume) or a known benign service?
- [ ] Is the domain known-bad or newly registered?
- [ ] What process on the host is making the queries?

Decision: confirmed tunnelling, High, the host is compromised; sensitive data exfiltration, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Is it C2 or exfiltration (or both)? | Volume and direction; whether large data left |
| What process is doing it? | EDR on the host |
| How did the host get compromised? | The host's recent history |
| What was carried? | Hard to read if encoded; estimate volume; assess what the host could access |
| Other hosts to the same domain? | DNS logs for the parent domain |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the host | SOC |
| Block the tunnelling domain and its resolver | SOC, network |
| Route DNS through inspected resolvers; block direct external DNS | Network |

## 6. Eradication and recovery

- [ ] Rebuild the compromised host; remove the malware.
- [ ] Force internal DNS resolution and block direct outbound DNS (port 53) from endpoints.
- [ ] Add the domain to blocklists and hunt historically.
- [ ] Monitor for 30 days.

## 7. Communication

SOC lead and network; CISO if data exfiltration or a serious intrusion.

## 8. Evidence to keep

The DNS query logs showing the tunnelling, the host and process, the domain, and an estimate of volume carried.

## 9. Lessons learned

Was outbound DNS uninspected and unrestricted? Should endpoints resolve only through controlled resolvers? Detections to add: high-entropy subdomains, DNS volume per host, TXT/NULL query spikes.
