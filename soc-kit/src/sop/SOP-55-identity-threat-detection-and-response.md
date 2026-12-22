---
id: SOP-55
title: Identity Threat Detection and Response
owner: SOC Lead
audience: L2 and L3 analysts, identity team
review: Every 12 months
summary: How to detect and respond to attacks on identity, the modern perimeter: account takeover, token theft, MFA abuse, and the privilege and federation attacks that follow.
---
## 1. Purpose

Attacks increasingly target identity rather than the network: stolen credentials, hijacked sessions, MFA abuse, and the misuse of the identity provider itself. Identity threat detection and response (ITDR) focuses the SOC on this. This procedure sets what to detect and how to respond when identity is attacked.

> NOTE: Identity is the modern perimeter. Many attacks now use valid credentials and sessions, not malware, so the signal is in sign-ins, tokens, MFA and privilege changes, not in antivirus. Watch the identity provider as closely as you watch endpoints.

## 2. Scope

Detecting and responding to identity threats for [ORGANISATION] across the identity provider (Entra ID, Okta, Google) and connected applications.

## 3. What to detect

| Signal | Attack |
|---|---|
| Login after failures, or password spraying | Brute force, credential stuffing |
| Sign-in from a new country, device or hosting IP | Account takeover |
| Impossible travel | Account takeover |
| New or changed MFA method | Attacker securing access |
| MFA push flooding, then an approval | MFA fatigue |
| Session or token reuse from a new location | Token or session theft (including adversary-in-the-middle) |
| New admin, privilege grant, or role change | Persistence and escalation |
| OAuth app consent to wide permissions | Consent phishing (SOP-57) |
| Changes to the identity provider itself (federation, trust, policy) | A serious, high-impact attack on the IdP |

## 4. Responding to an identity threat

1. Confirm the signal: is it a real takeover, or a benign change (travel, new device, a role change)?
2. For a confirmed compromise, contain the account: reset password, revoke all sessions and tokens, review MFA methods (SOP-25).
3. Remove attacker persistence: added MFA methods, OAuth consents, inbox rules, app passwords.
4. Scope: what did the account access, and did the attacker reach other accounts or the IdP itself?
5. For an attack on the identity provider (federation or trust changes), escalate to P1; this can affect every account.

> WARNING: A password reset alone does not eject an attacker who has a stolen session token. Always revoke sessions and tokens too, and remove any MFA method or OAuth consent the attacker added, or they stay in.

## 5. Hardening the SOC watches for

- [ ] Phishing-resistant MFA (hardware keys, passkeys) on admins and sensitive users.
- [ ] Legacy and basic authentication disabled (it bypasses MFA).
- [ ] Conditional access or equivalent policies in place.
- [ ] Tight control and monitoring of identity-provider admin access.

## 6. Pivot and scope

Identity compromise rarely stops at one account. Sweep for the attacker's IPs, user agents and tokens across other accounts, and check what the compromised account could reach (mail, files, cloud, apps).

## 7. Records

Record the identity threat, the response, the persistence removed, and the scope.

## 8. Review

Reviewed every 12 months.
