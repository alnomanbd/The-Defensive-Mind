---
id: PB-31
title: Secrets Leaked in Code Repositories
owner: SOC Lead
audience: SOC analyst (L2), cloud and development teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a secret (an API key, cloud credential, token or password) is committed to a code repository, especially a public one, where attackers scan for them within minutes.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-31 |
| **Default severity** | High; Critical for a live cloud or production credential in a public repository |
| **Escalate to Critical when** | A powerful live credential (cloud admin, production) is public, or there is sign it was used |
| **MITRE ATT&CK** | T1552.001 Credentials in Files, T1552.004 Private Keys, T1078.004 Cloud Accounts |
| **Typical alerts** | Secret-scanning alert (GitHub, GitLab), a provider notification of an exposed key, a secret found in a public or internal repository |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A secret committed to a code repository is one of the fastest-exploited exposures there is: automated scanners find keys in public repositories within minutes of the commit. The secret must be treated as compromised the moment it is public, revoked and rotated, and its usage checked. Success for the defender: the secret is revoked fast, any use of it is scoped, and it is removed from the repository history so it cannot be found again.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| Secret-scanning alert | GitHub, GitLab, scanning tools |
| A cloud or service provider notice of an exposed key | The provider |
| A secret found in a repository (public or internal) | Scanning, review |

## 3. Triage (first 15 to 30 minutes)

- [ ] What is the secret: a cloud key, API token, private key, password?
- [ ] Is it live, and how powerful (read-only, admin, production)?
- [ ] Is the repository public or internal, and for how long has the secret been there?
- [ ] Any sign the secret has been used?

Decision: a live, powerful secret in a public repo, Critical, revoke now; an internal or low-privilege secret, High, revoke and rotate.

> WARNING: Treat a secret as compromised the instant it is public, even if you see no use yet. Public repositories are scanned continuously; a live cloud key can be abused within minutes. Revoke and rotate first, investigate second.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Has the secret been used? | The service's audit logs for the key or token, from the commit time |
| What could it access? | The permissions of the credential |
| How long was it exposed? | Commit history; when it went public |
| Was it used maliciously? | Unusual activity with the credential; for cloud, follow PB-16 |

## 5. Containment

| Action | Owner |
|:---|:---|
| Revoke or deactivate the secret immediately | The owning team |
| For a cloud key, follow the cloud compromise playbook (PB-16) | Cloud team |
| Rotate the secret and update the systems that use it | The owning team |

## 6. Eradication and recovery

- [ ] Remove the secret from the repository history (not just the latest commit).
- [ ] Replace long-lived secrets with short-lived credentials where possible.
- [ ] Enable secret scanning and push protection so secrets are blocked before they are committed.
- [ ] Move secrets into a secrets manager, out of code and config.
- [ ] Monitor the affected service for 30 days.

## 7. Communication

The owning team at once; CISO for a powerful live credential; follow the cloud compromise path if a cloud key was used.

## 8. Evidence to keep

The secret-scanning alert, the commit and repository details, the service audit logs, and the revocation and rotation record.

## 9. Lessons learned

Why did a secret reach the repository? Is secret scanning and push protection enabled, and are secrets kept in a manager? Detections to add: secret scanning across all repositories, provider exposure notices.
