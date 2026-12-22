---
id: SOP-34
title: Dark Web and Brand Monitoring
owner: Threat Intelligence Analyst
audience: L1 and L2 analysts
review: Every 12 months
summary: How to monitor for the organisation's exposure outside its walls: leaked credentials, data for sale, look-alike domains and brand abuse, and what to do when something turns up.
---
## 1. Purpose

Attacks often show their first signs outside your network: company credentials in a breach dump, data offered on a forum, a look-alike domain registered to phish your staff or customers. This procedure monitors for that exposure and turns a finding into a response.

> WARNING: Monitoring is passive. The SOC observes exposure from safe sources; it does not log in to criminal forums, buy data, or interact with threat actors. Anything beyond passive observation needs legal approval and usually a specialist provider.

## 2. Scope

Monitoring for [ORGANISATION]'s external exposure: leaked credentials, leaked or sold data, look-alike domains, and brand abuse.

## 3. What to monitor

| Area | What to look for |
|---|---|
| Credential exposure | Company email addresses and passwords in breach dumps and infostealer logs |
| Data exposure | Company data offered or posted on leak sites and forums |
| Ransomware leak sites | Posts naming your organisation, suppliers or customers |
| Look-alike domains | Newly registered domains imitating yours, for phishing or fraud |
| Brand abuse | Fake accounts, apps or sites using your name or logo |

## 4. Procedure

### 4.1 Routine monitoring

- [ ] Check credential-exposure sources for new company exposures (daily or as the feed updates).
- [ ] Watch for new look-alike domain registrations.
- [ ] Check ransomware leak sites for mentions of the organisation, suppliers and customers.

### 4.2 When something is found

| Finding | Response |
|---|---|
| Leaked company credentials | Reset affected accounts; treat as possible compromise (account compromise, credential leak playbooks) |
| Company data for sale or posted | Escalate: assess what data, involve legal and leadership; follow the data exposure process |
| A look-alike domain | Monitor and, where it is used to phish, block it and start a takedown through the registrar or a provider |
| Ransomware leak-site post naming you | Treat as a serious incident; escalate immediately |

### 4.3 Takedowns

Takedowns of phishing domains, fake accounts and leaked data usually go through the registrar, platform, or a specialist takedown service, often with legal. The SOC gathers the evidence and raises the request; it does not act unlawfully.

## 5. Records

Record findings, their assessment, and the response (resets, escalations, takedowns requested).

## 6. Review

Reviewed every 12 months.
