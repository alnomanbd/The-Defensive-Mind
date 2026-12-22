---
id: PB-22
title: Command and Control Beaconing
owner: SOC Lead
audience: SOC analyst (L2/L3)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a host is beaconing to a command-and-control (C2) server: regular callbacks that let an attacker control it. Finding the beacon finds the compromised host.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-22 |
| **Default severity** | High; a beacon means an actively controlled host |
| **Escalate to Critical when** | The host is a server or reaches crown jewels, or the C2 is tied to ransomware or data theft |
| **MITRE ATT&CK** | T1071 Application Layer Protocol, T1071.001 Web Protocols, T1573 Encrypted Channel, T1008 Fallback Channels, T1105 Ingress Tool Transfer |
| **Typical alerts** | Regular connections to one destination at a steady interval, a C2 domain or IP from threat intel, a known C2 framework signature, traffic to a newly registered domain |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Beaconing is a compromised host calling home to a command-and-control server at a regular interval, waiting for instructions. It is one of the clearest signs of an active intrusion. Finding the beacon finds the compromised host and often the attacker's infrastructure. Success for the defender: the beaconing host is found and contained, the C2 is blocked, and the full scope of the compromise is investigated.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Regular, repeated connections to one destination | Proxy, firewall, NetFlow, Zeek |
| A known C2 domain or IP | Threat intel, DNS, proxy |
| A C2 framework signature (Cobalt Strike, Sliver) | IPS, EDR |
| Traffic to a newly registered or rare domain | DNS, proxy |

**False positives:** software update checks, telemetry, monitoring agents, legitimate polling applications.

## 3. Triage (first 15 to 30 minutes)

- [ ] Which internal host is beaconing, and to where?
- [ ] Is the destination known-bad, or could it be legitimate polling?
- [ ] What is the interval and pattern (steady beaconing versus normal traffic)?
- [ ] What process on the host is making the connection?

Decision: confirmed C2, High, the host is compromised; server or crown-jewel reach, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What process is beaconing? | EDR process-to-network mapping on the host |
| How did it get there? | The host's recent history: malware, exploit, phishing |
| Is the C2 known? | Threat intel on the domain or IP; link to a campaign |
| Did the attacker act through it? | Commands, downloads, lateral movement, data staging |
| Other hosts to the same C2? | Search all hosts for the destination |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the beaconing host | SOC |
| Block the C2 domain and IP at proxy, DNS and firewall | SOC, network |
| Search for and isolate other hosts beaconing to the same C2 | SOC |

## 6. Eradication and recovery

- [ ] Rebuild the compromised host; remove the malware and persistence.
- [ ] Close the entry that put the beacon there.
- [ ] Add the C2 indicators to blocklists and hunt historically for earlier contact.
- [ ] Monitor for 30 days for the beacon's return or new C2.

## 7. Communication

SOC lead and infra; CISO and the war room for a server or wider compromise.

## 8. Evidence to keep

The beaconing connections, the process on the host, the C2 indicators, and the host timeline.

## 9. Lessons learned

How did the host get compromised? Did outbound monitoring catch the beacon, and how fast? Detections to add: beaconing patterns (regular interval to one destination), connections to newly registered domains, known C2 signatures.
