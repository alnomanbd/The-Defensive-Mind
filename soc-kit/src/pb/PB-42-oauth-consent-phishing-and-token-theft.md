---
id: PB-42
title: OAuth Consent Phishing and Token Theft
owner: SOC Lead
audience: SOC analyst (L2), identity team
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker tricks a user into granting a malicious app access to their data (consent phishing), or steals OAuth tokens. This access survives a password reset, so it needs separate removal.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-42 |
| **Default severity** | High; the access persists through a password reset |
| **Escalate to Critical when** | A wide-permission grant on a privileged or executive account, or mass data access |
| **MITRE ATT&CK** | T1528 Steal Application Access Token, T1550.001 Application Access Token, T1566 Phishing, T1098.001 Additional Cloud Credentials |
| **Typical alerts** | A new OAuth app consent to wide permissions, an unfamiliar app accessing mail or files, a consent-phishing email, token use from a new location |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

In consent phishing, the attacker sends a link that asks the user to grant a malicious application access to their data (mail, files, profile). The user never gives their password, but the granted app token lets the attacker read their data, and it keeps working after a password reset because it is a separate grant. Token theft (stealing OAuth tokens directly) has the same effect. Success for the defender: the malicious app or token is revoked, what it accessed is scoped, and consent is tightened so it does not happen again.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| A new OAuth app consent to wide permissions | IdP audit logs |
| An unfamiliar app accessing mail or files | App access logs |
| A consent-phishing email (a link to grant app access) | Reported phishing, mail logs |
| Token use from a new location or in an unusual pattern | Sign-in and token logs |

## 3. Triage (first 15 to 30 minutes)

- [ ] What app was consented to, and what permissions (read all mail, all files)?
- [ ] Whose account, and is it privileged or executive?
- [ ] Is the app known and legitimate, or malicious?
- [ ] Has the app already accessed data?

Decision: a malicious or over-permissioned app consent, High; wide permissions on a privileged account or mass access, Critical.

> WARNING: A malicious OAuth grant is persistence that a password reset does not remove, because it is a separate app authorisation, not a login. You must revoke the app consent and its tokens, or the attacker keeps access to the data through the app.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What did the app access? | App access and audit logs: mail, files, data read |
| How was the consent obtained? | The consent-phishing email or link |
| Who else granted the same app? | IdP audit logs across users |
| Any other persistence? | Mailbox rules, added credentials |

## 5. Containment

| Action | Owner |
|:---|:---|
| Revoke the malicious app's consent and its tokens | Identity team |
| Revoke the user's sessions; reset the password as a precaution | Identity team |
| Remove any other persistence (rules, credentials) | Identity team |
| Block the app and the consent-phishing sender | SOC, identity |

## 6. Eradication and recovery

- [ ] Restrict user consent: require admin approval for apps requesting sensitive permissions.
- [ ] Review and remove over-permissioned and unused third-party apps.
- [ ] Monitor OAuth consents and app access going forward (SOP-57).
- [ ] Warn and educate users about consent prompts.
- [ ] Monitor the affected accounts for 30 days.

## 7. Communication

User and identity team; CISO for a privileged account or mass access; legal and privacy if data was accessed.

## 8. Evidence to keep

The consent event and the app details, the app's access logs, the phishing lure, and the affected accounts.

## 9. Lessons learned

Could users grant wide app permissions without approval? Are OAuth consents monitored? Detections to add: new consents to wide permissions, unfamiliar apps accessing data, consent-phishing lures.
