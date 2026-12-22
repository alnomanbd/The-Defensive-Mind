---
id: SOP-57
title: SaaS Security Monitoring
owner: SOC Lead
audience: L2 analysts, identity and SaaS admins
review: Every 12 months
summary: How to monitor the software-as-a-service (SaaS) apps that hold the organisation's data: configuration drift, risky OAuth app grants, and account and data abuse, using SaaS security posture management (SSPM) and audit logs.
---
## 1. Purpose

Company data increasingly lives in SaaS apps (email and collaboration, file storage, CRM, HR). These are outside the traditional network and have their own settings, logs and risks. This procedure monitors them: their configuration, the third-party apps connected to them, and abuse of accounts and data.

## 2. Scope

Monitoring SaaS applications that hold [ORGANISATION] data, using SaaS security posture management (SSPM) and the apps' own audit logs.

## 3. What to monitor

| Area | What to watch |
|---|---|
| Configuration (SSPM) | Sharing set too open, security settings weakened, MFA not enforced, admin sprawl |
| OAuth and third-party apps | Apps granted access to data, especially wide or risky permissions |
| Account activity | Risky sign-ins, admin changes, mass download, external sharing |
| Data movement | Large exports, sharing to personal or external accounts |

## 4. OAuth consent and third-party app risk

Attackers increasingly trick users into granting a malicious app access to their data (consent phishing), which survives a password reset because it is a separate grant.

- [ ] Monitor new OAuth app consents, especially to wide permissions (read all mail, all files).
- [ ] Review which third-party apps have access to company data, and remove ones that are unused or over-permissioned.
- [ ] Treat a sudden consent to a wide-permission app as possible consent phishing; investigate and revoke.

> WARNING: A malicious OAuth app grant is persistence that a password reset does not remove. When containing a compromised account, check for and revoke attacker-granted app consents, or the attacker keeps access to the data through the app.

## 5. Procedure

1. Use SSPM (or the app's own security centre) to watch configuration; alert on drift from the secure baseline.
2. Watch the audit logs for risky sign-ins, admin changes, mass download and external sharing.
3. Monitor OAuth consents and connected apps.
4. On a finding, triage like any alert; for account compromise or data movement, follow the matching playbook.

## 6. Baseline and hardening the SOC watches for

- [ ] MFA enforced, legacy auth off.
- [ ] Sharing and guest access controlled.
- [ ] Admin roles few and monitored.
- [ ] Third-party app access reviewed.
- [ ] Audit logging on and flowing to the SIEM.

## 7. Records

Record SaaS findings, OAuth app reviews, and the response.

## 8. Review

Reviewed every 12 months.
