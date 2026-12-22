---
id: PB-41
title: Deepfake Voice or Video Fraud
owner: SOC Lead
audience: SOC analyst (L2), finance, communications
review: Every 6 months, and after every real incident that used this playbook
summary: How to respond when an attacker uses an AI-generated voice or video to impersonate an executive or colleague and trick staff into payments, data, or access. Verification through a known channel is the defence.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-41 |
| **Default severity** | High; Critical when money moved or sensitive access or data was given |
| **Escalate to Critical when** | A payment was made, or sensitive data or access was handed over |
| **MITRE ATT&CK** | T1656 Impersonation, T1598 Phishing for Information, T1534 Internal Spearphishing |
| **Typical alerts** | A staff report of a suspicious call or video from an "executive", an urgent payment or data request by voice or video, a request that bypasses normal process, finance querying an unusual instruction |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Attackers now use AI-generated voice and video to impersonate executives and colleagues convincingly, on a call or even a video meeting, to pressure staff into urgent payments, data sharing or granting access. A realistic voice or face is no longer proof of identity. The defence is verification through a separate, known channel, and a culture where urgent requests are checked, not obeyed. Success for the defender: the fraud is caught, any payment is recalled fast, and staff are reminded that voice and video can be faked.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| A staff report of a suspicious call or video from an "executive" | User report |
| An urgent payment or data request by voice or video | Finance, the recipient |
| A request that bypasses normal process or pressures for speed | The recipient |
| Finance querying an unusual instruction | Finance |

## 3. Triage (first 15 to 30 minutes)

- [ ] What was requested: a payment, data, access, a change?
- [ ] Has it been acted on? If money moved, start the recall now (PB-02).
- [ ] Who was impersonated, and how (voice call, video, voicemail)?
- [ ] Was the request verified through a known channel? If not, treat as fraud.

Decision: request not yet acted on, High, stop and verify; payment made or data or access given, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What was acted on? | Payments, data shared, access granted |
| How was the impersonation delivered? | The call or meeting details, numbers, platforms |
| Who else was targeted? | Similar requests to other staff |
| Is any account also compromised? | Whether the impersonation was paired with account access |

## 5. Containment

| Action | Owner |
|:---|:---|
| For a payment, call the bank to recall or freeze it immediately (PB-02) | Finance |
| For data or access given, contain and revoke it | SOC, identity |
| Warn staff a deepfake fraud is in progress, through a trusted channel | Communications |

## 6. Eradication and recovery

- [ ] Reinforce the call-back rule: verify any urgent payment, data or access request through a separate known channel, never the one the request came on.
- [ ] Apply this to voice and video, not just email; a face or voice is not proof.
- [ ] Add out-of-band verification to finance and sensitive processes.
- [ ] Train staff on deepfake red flags.

## 7. Communication

Finance and the targeted staff at once; CISO; communications to warn staff; legal and the bank for any fraud.

## 8. Evidence to keep

The request details (call records, the message or recording if available), what was acted on, and the people targeted.

## 9. Lessons learned

Did the process rely on recognising a voice or face? Is out-of-band verification required for payments and sensitive requests? Reinforce in awareness training that voice and video can be convincingly faked.
