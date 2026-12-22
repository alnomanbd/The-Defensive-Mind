---
id: PB-28
title: Lost or Stolen Device
owner: SOC Lead
audience: SOC analyst (L1/L2), IT and identity teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a laptop, phone or other device is lost or stolen: protect the data on it, cut off its access, and decide whether it is a data breach, moving fast because time matters.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-28 |
| **Default severity** | Medium; High if the device held sensitive data or was unencrypted |
| **Escalate to Critical when** | An unencrypted device with sensitive or regulated data is lost, or there is sign of access after loss |
| **MITRE ATT&CK** | T1078 Valid Accounts, T1111 MFA Interception, T1530 Data from Local System |
| **Typical alerts** | A user or manager reports a lost or stolen device; a device reported stolen with a police reference; a managed device going offline unexpectedly |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A lost or stolen device is a risk on two fronts: the data stored on it, and its access to company systems (saved sessions, keys, MFA). Encryption is the main protection for the data; cutting off access protects the systems. Speed matters: the sooner you lock, wipe and revoke, the less exposure. Success for the defender: the device's access is cut, its data is protected or wiped, and whether this is a reportable breach is decided with facts.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| A reported lost or stolen device | User, manager, service desk |
| A managed device unexpectedly offline | Endpoint management |
| Sign-in attempts from the device after it was lost | Sign-in logs |

## 3. Triage (first 15 to 30 minutes)

- [ ] What device, whose, and what did it hold (data, access)?
- [ ] Was it encrypted and screen-locked?
- [ ] What access did it have: saved sessions, keys, MFA, VPN?
- [ ] Any sign of use after the loss?

Decision: encrypted, locked, no sensitive data, Medium, lock and revoke; unencrypted with sensitive data, High, treat as possible data breach.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What data was on it? | The device's role and the user's work; classification |
| What access did it have? | Saved credentials, sessions, keys, MFA enrolment |
| Any use after loss? | Sign-in logs, device check-ins, location if available |
| Encryption status | Device management records |

## 5. Containment

| Action | Owner |
|:---|:---|
| Remotely lock and, if warranted, wipe the device | IT, endpoint management |
| Revoke the device's sessions and tokens; reset the user's credentials | Identity team |
| Remove the device's MFA enrolment | Identity team |
| Block the device from company systems | IT |

## 6. Eradication and recovery

- [ ] Confirm the wipe or that encryption protects the data.
- [ ] Reissue the user a device and credentials.
- [ ] Ensure encryption, screen lock and remote wipe are enforced on all devices (prevention).
- [ ] Monitor the user's accounts for 30 days.

## 7. Communication

User and their manager; IT for the device actions; CISO, legal and privacy if sensitive or regulated data was on an unencrypted device, because it may be a notifiable breach.

## 8. Evidence to keep

The report (with any police reference), the device's data and access profile, the encryption status, and the lock or wipe confirmation.

## 9. Lessons learned

Was the device encrypted and remotely wipeable? Were sessions long-lived? Reinforce device security and fast reporting in awareness training. Encryption and screen lock turn most device losses into a non-event.
