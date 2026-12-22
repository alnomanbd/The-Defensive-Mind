---
id: PB-17
title: Cloud Storage Exposure
owner: SOC Lead
audience: SOC analyst (L2), cloud team
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when cloud storage (an S3 bucket, Azure blob, Google Cloud bucket) is exposed publicly or over-shared, risking data leakage: confirm what is exposed, close it, and assess whether data was taken.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-17 |
| **Default severity** | High; Critical if sensitive or regulated data was exposed or downloaded |
| **Escalate to Critical when** | Personal, payment or health data was exposed, or there is evidence of mass download |
| **MITRE ATT&CK** | T1530 Data from Cloud Storage, T1619 Cloud Storage Object Discovery, T1567 Exfiltration Over Web Service |
| **Typical alerts** | CSPM or CNAPP finding (public bucket, bucket policy change), a bucket made public, anomalous access to storage, external report of exposed data |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Cloud storage is a common source of data leaks: a bucket set to public, a policy change that opens it, or over-broad sharing. The exposure may be a misconfiguration or the result of an attacker with cloud access. Success for the defender: the exposure is closed fast, what was exposed and whether it was accessed is established, and legal can decide on notification with facts.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Posture finding: public bucket or container | CSPM, CNAPP |
| Bucket policy or ACL changed to public | Cloud audit logs (PutBucketPolicy, PutBucketAcl) |
| Anomalous or external access to storage | Storage access logs |
| External report (researcher, customer) of exposed data | Abuse mailbox |

**False positives:** a bucket intended to be public (a website, public assets), an approved sharing change.

## 3. Triage (first 15 to 30 minutes)

- [ ] What is exposed, and is it meant to be public (a website) or not?
- [ ] What data is in it, and how sensitive (personal, payment, confidential)?
- [ ] How did it become exposed: a change (who and when), or an attacker?
- [ ] Any sign it was accessed or downloaded from outside?

Decision: meant to be public, close with a note; sensitive data exposed, High or Critical, close the exposure now and assess access.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Who changed it, and was it an attacker? | Cloud audit logs for the policy change; the identity and whether it is compromised |
| What data was exposed? | The bucket contents and classification; the data owner |
| Was it accessed? | Storage access logs: external IPs, volume, downloads |
| How long was it open? | From the change time to now |

## 5. Containment

| Action | Owner |
|:---|:---|
| Remove public access; restore the secure policy | Cloud team |
| If an attacker changed it, contain the identity (PB-16) | Cloud team |
| Preserve access logs before retention removes them | SOC |

## 6. Eradication and recovery

- [ ] Fix the root cause: the misconfiguration or the compromised identity.
- [ ] Enable and enforce block-public-access settings and posture monitoring.
- [ ] Rotate any secrets that were in the exposed storage.
- [ ] Monitor the storage and the identity for 30 days.

## 7. Communication

Cloud team and data owner at once; CISO, legal and privacy if sensitive or regulated data was exposed, because notification deadlines may apply.

## 8. Evidence to keep

The audit log of the change, storage access logs, the list and classification of exposed data, and the duration of exposure.

## 9. Lessons learned

Why was public access possible? Was block-public-access enforced and posture monitored? Detections to add: bucket made public, policy and ACL changes, anomalous storage access.
