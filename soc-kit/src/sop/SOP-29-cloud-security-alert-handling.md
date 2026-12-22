---
id: SOP-29
title: Cloud Security Alert Handling
owner: SOC Lead
audience: L2 and L3 analysts, cloud team
review: Every 12 months
summary: How to triage cloud security alerts (GuardDuty, Defender for Cloud, Security Command Center and the audit logs), where identity is the perimeter and the attacker uses the API, not malware.
---
## 1. Purpose

Cloud attacks look different: no malware, just valid credentials making API calls. This procedure triages cloud alerts correctly, scopes them across all regions and accounts, and responds in a way that fits the cloud, where identity, not the network, is the perimeter.

> NOTE: In the cloud the attacker uses the same API calls as your engineers. The signal is in who did what, from where, and whether it is normal, not in a malicious file. Think in terms of identities, keys, regions and logging, not hosts and antivirus.

## 2. Scope

Cloud security alerts for [ORGANISATION] across AWS, Azure and Google Cloud: provider threat detection (GuardDuty, Defender for Cloud, Security Command Center), posture findings, and the audit logs (CloudTrail and equivalents).

## 3. Procedure

### 3.1 Triage

- [ ] What fired, on which account, region and identity?
- [ ] Which credential or principal: a user, a role, an access key, a service account?
- [ ] Does the owner recognise the activity? Ask them directly, not by email to a possibly compromised account.
- [ ] What permissions does the identity have? Admin or wide permissions raise severity.

### 3.2 Scope across all regions

Cloud attackers operate in any region, often unused ones.

- [ ] What did the identity do in the last day, in every region?
- [ ] Did it create new identities, keys, or roles (persistence)?
- [ ] Did it change or disable logging (StopLogging, DeleteTrail, diagnostic settings)?
- [ ] Did it touch data (storage access, snapshots shared, buckets made public)?
- [ ] Did it start costly resources (large compute in unused regions)?

### 3.3 Decide

| Finding | Action |
|---|---|
| Known change, owner confirms | Note and close |
| Read-only unexpected activity | Contain the credential; investigate |
| Writes, new identities, logging changes, data access, high spend | Escalate to P1; follow the cloud account compromise playbook |

### 3.4 Respond

Follow the cloud account compromise playbook for a confirmed compromise. Key moves: deactivate the leaked credential (do not delete yet, keep it for log searches), revoke sessions, remove attacker-created identities in all regions, restore and protect logging, and rotate exposed secrets.

> WARNING: Killing only the leaked key is not enough if the attacker created a second identity to persist. Scope every region and remove everything the attacker created, or they stay in.

## 4. Common false positives

A new automation or Terraform pipeline, an engineer travelling or using a new VPN, a scheduled cost-saving job, a cloud posture scanner with read-only roles.

## 5. Records

Record the alert, the identity, the scope across regions, what was found, and the response.

## 6. Review

Reviewed every 12 months.
