---
id: PB-46
title: Session Hijacking and Adversary-in-the-Middle Phishing
owner: SOC Lead
audience: SOC analyst (L2), identity team
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker steals a logged-in session to bypass the password and MFA entirely: a stolen session cookie, or an adversary-in-the-middle (AiTM) phishing page that proxies the login and captures the live session.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-46 |
| **Default severity** | High; it defeats MFA, so a password reset alone does not help |
| **Escalate to Critical when** | A privileged, finance or executive account, or mass data access follows |
| **MITRE ATT&CK** | T1539 Steal Web Session Cookie, T1550.004 Web Session Cookie, T1557 Adversary-in-the-Middle, T1566 Phishing |
| **Typical alerts** | A session active from a new location without a fresh login, an AiTM phishing page in a reported email, token reuse, sign-in with a valid session but no MFA event, impossible travel on a session |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Instead of stealing a password, the attacker steals the logged-in **session**: the cookie or token that proves you already authenticated. This bypasses the password and MFA completely, because the session is already past them. It is stolen by an infostealer (cookie theft) or by an adversary-in-the-middle (AiTM) phishing page that sits between the user and the real login, relaying everything and capturing the live session. Because the password is not the issue, resetting it alone does not help: the session must be revoked. Success for the defender: the stolen session is revoked, the account is contained, and the user is protected against the next attempt.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| A session active from a new location with no fresh login or MFA | Sign-in and token logs |
| An AiTM phishing page in a reported email (a proxy of your login) | Reported phishing, mail, URL analysis |
| Token reuse from a new device or IP | Token and sign-in logs |
| Impossible travel on an existing session | Sign-in logs |

## 3. Triage (first 15 to 30 minutes)

- [ ] Is there an active session from an unexpected place with no fresh authentication?
- [ ] How was it stolen: infostealer (cookie theft, PB-08) or AiTM phishing?
- [ ] Whose account, and is it privileged?
- [ ] What has the session done?

Decision: a confirmed stolen session, High; privileged account or mass access, Critical.

> WARNING: A stolen session bypasses the password and MFA, so resetting the password does not eject the attacker. You must revoke the session and refresh tokens. Until you do, the attacker stays logged in with full access.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| How was the session stolen? | AiTM phishing (a proxy login page) or infostealer (PB-08) |
| What did the session do? | Account activity: mail rules, downloads, app access, further actions |
| Is the device infected (infostealer)? | The user's endpoint (PB-08) |
| Who else was targeted? | The same AiTM campaign to other users |

## 5. Containment

| Action | Owner |
|:---|:---|
| Revoke all sessions and refresh tokens for the account | Identity team |
| Reset the password and review MFA methods | Identity team |
| Remove attacker persistence (rules, OAuth apps) | Identity team |
| For infostealer, isolate and clean the endpoint (PB-08) | SOC |
| Block the AiTM phishing infrastructure | SOC |

## 6. Eradication and recovery

- [ ] Confirm the session is dead and the account is clean.
- [ ] Move to phishing-resistant MFA (hardware keys, passkeys), which resists AiTM.
- [ ] Shorten session lifetimes and use conditional access (bind sessions to device or location).
- [ ] For infostealer, follow PB-08 fully (rotate all credentials on the host).
- [ ] Monitor the account for 30 days.

## 7. Communication

User and identity team; CISO for a privileged account or wider campaign; warn other users if an AiTM campaign is active.

## 8. Evidence to keep

The session and token logs, the AiTM phishing page and email (or the infostealer evidence), and the account activity.

## 9. Lessons learned

Was MFA phishing-resistant? AiTM defeats SMS and app MFA but not hardware keys or passkeys. Were sessions long-lived? Detections to add: sessions from new locations without fresh MFA, token reuse, AiTM phishing patterns.
