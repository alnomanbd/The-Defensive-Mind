---
id: PB-38
title: Rogue Wi-Fi and Network Device
owner: SOC Lead
audience: SOC analyst (L2), network and facilities teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond to an unauthorised device on the network: a rogue access point, an unknown device plugged into a port, or a fake Wi-Fi network imitating yours to capture credentials.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-38 |
| **Default severity** | Medium to High depending on access gained and whether credentials were captured |
| **Escalate to Critical when** | A rogue device has reached internal systems or captured credentials at scale |
| **MITRE ATT&CK** | T1200 Hardware Additions, T1557 Adversary-in-the-Middle, T1557.004 Evil Twin, T1498 Network Denial of Service |
| **Typical alerts** | An unknown device on a switch port or wireless, a new access point broadcasting, a Wi-Fi network imitating the corporate SSID, rogue DHCP, MAC anomalies |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A rogue network device is unauthorised hardware on or near the network: an access point plugged in to create a backdoor, an unknown device on a port, or a fake "evil twin" Wi-Fi that imitates the corporate network to capture credentials and intercept traffic. It needs the SOC, network and facilities teams together, because it has a physical element. Success for the defender: the device is located and removed, what it reached or captured is assessed, and network access control is tightened.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| An unknown device on a switch port or wireless | NAC, switch logs, wireless controller |
| A new access point broadcasting | Wireless intrusion detection |
| A Wi-Fi network imitating the corporate SSID | Wireless monitoring, user reports |
| Rogue DHCP or ARP anomalies | Network monitoring |

## 3. Triage (first 15 to 30 minutes)

- [ ] What is the device, and where (which port, location, or wireless)?
- [ ] Is it a rogue AP, an evil twin, or an unknown wired device?
- [ ] What network access does it have?
- [ ] For an evil twin, are users connecting and could credentials be captured?

Decision: unknown device with network access, Medium to High; evil twin capturing credentials, or internal access gained, High to Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Where is the device physically? | Switch port mapping, wireless triangulation, facilities |
| What did it reach? | Network logs for the device's traffic |
| For an evil twin, who connected? | Wireless logs; affected users' credentials |
| Who placed it? | Physical access logs, cameras (with facilities) |

## 5. Containment

| Action | Owner |
|:---|:---|
| Disable the switch port or block the device | Network |
| Locate and physically remove the device | Facilities, network |
| For an evil twin, reset credentials of users who may have connected | Identity team |

## 6. Eradication and recovery

- [ ] Remove the device and confirm no others.
- [ ] Enforce network access control (802.1X), disable unused ports, and monitor for rogue APs.
- [ ] For evil twins, educate users and prefer certificate-based Wi-Fi authentication.
- [ ] Monitor affected users and the network.

## 7. Communication

Network and facilities teams; SOC lead; CISO if internal access was gained or credentials captured at scale.

## 8. Evidence to keep

The device identification and location, its network activity, affected users (evil twin), and physical access records.

## 9. Lessons learned

How did an unauthorised device get on the network or near it? Is network access control enforced and are unused ports disabled? Detections to add: unknown devices on ports, rogue APs, evil-twin SSIDs, rogue DHCP.
