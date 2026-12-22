---
id: PB-39
title: Third-Party and Vendor Breach
owner: SOC Lead
audience: SOC analyst (L2), procurement, legal
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a third party you rely on is breached: a supplier, SaaS provider or partner with access to your systems or data. Their incident can become yours, and you often depend on them for the facts.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-39 |
| **Default severity** | Medium to High depending on their access to you and the data involved |
| **Escalate to Critical when** | A provider with broad access to your systems or holding your sensitive data is breached |
| **MITRE ATT&CK** | T1199 Trusted Relationship, T1195 Supply Chain Compromise, T1078 Valid Accounts |
| **Typical alerts** | A vendor or partner notifies you of a breach, news of a provider breach, suspicious activity from a vendor's access or integration, your data appearing from a provider breach |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

When a supplier, SaaS provider or partner is breached, their incident can reach you through the access they hold or the data they store for you. You often cannot investigate their systems and must rely on their disclosure, while protecting yourself. Success for the defender: the provider's access to you is assessed and contained, your exposed data is understood, and your own environment is checked for abuse of that trusted access.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| A vendor or partner notifies you of a breach | The provider |
| News of a provider breach | Media, threat intel |
| Suspicious activity from a vendor's access or integration | Your logs for their accounts |
| Your data appearing from a provider breach | Dark web monitoring, notification |

## 3. Triage (first 15 to 30 minutes)

- [ ] Which provider, and what access do they have to us (accounts, integration, network)?
- [ ] What data of ours do they hold?
- [ ] Is there sign of their access being abused in our environment?
- [ ] What has the provider disclosed?

Decision: a provider with broad access or our sensitive data, High to Critical; limited access and no sensitive data, Medium.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What can the provider's access reach in our environment? | The integration, accounts, permissions |
| Has that access been abused? | Our logs for the provider's accounts and integration |
| What data of ours is exposed? | What they hold; their disclosure |
| Is our own environment affected? | Hunt for abuse of the trusted access |

## 5. Containment

| Action | Owner |
|:---|:---|
| Restrict or cut the provider's access until it is safe | IT, identity |
| Rotate shared credentials and keys | Owners |
| Block any indicators the provider shares | SOC |
| Monitor the provider's integration closely | SOC |

## 6. Eradication and recovery

- [ ] Restore the provider's access only when confirmed safe, scoped tightly.
- [ ] Rotate all secrets shared with the provider.
- [ ] Review the provider's security and the contract (breach notice, requirements).
- [ ] Reduce the access and data you give third parties to the minimum.
- [ ] Assess and, if needed, report exposure of your data.

## 7. Communication

SOC lead, procurement and legal; CISO for a significant exposure; legal and privacy for exposure of your or your customers' data. Coordinate with the provider for facts.

## 8. Evidence to keep

The provider's disclosure, your logs for their access, the data they hold, and the contract terms.

## 9. Lessons learned

How much access and data did this provider have, and could it be reduced? Does the contract require breach notice and security standards? Detections to add: monitoring of vendor accounts and integrations for abuse.
