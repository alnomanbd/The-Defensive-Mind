---
id: SOP-60
title: Continuous Threat Exposure Management
owner: SOC Manager with the vulnerability team
audience: SOC manager, vulnerability and cloud teams, L3
review: Every 12 months
summary: How to run continuous threat exposure management (CTEM): find, prioritise and reduce your real attack surface continuously, focusing on what an attacker could actually reach and exploit, not just raw vulnerability counts.
---
## 1. Purpose

Continuous threat exposure management (CTEM) is an ongoing cycle to find and reduce the exposure an attacker could actually use, across the external attack surface, vulnerabilities, identities and misconfigurations. It prioritises by real exploitability and impact, not by a raw count of findings. This procedure runs that cycle.

> NOTE: A list of ten thousand vulnerabilities is not a plan. CTEM asks a sharper question: which exposures could an attacker actually reach and exploit to cause real harm? A handful of exploitable, internet-facing, crown-jewel exposures matter more than thousands of low-risk internal ones.

## 2. Scope

Continuous threat exposure management for [ORGANISATION], across the external attack surface, vulnerabilities, cloud posture, identities and misconfigurations.

## 3. The cycle

| Stage | What happens |
|---|---|
| Scope | Decide what matters: crown jewels, internet-facing systems, key identities |
| Discover | Find the exposures: external attack surface, vulnerabilities, misconfigurations, over-permissions |
| Prioritise | Rank by real exploitability and impact, not raw severity or count |
| Validate | Confirm an exposure is actually reachable and exploitable (link to BAS, pen test, attack-path analysis) |
| Mobilise | Get the exposures fixed, with owners and tracking |

Then repeat, continuously.

## 4. What to look at

- [ ] External attack surface: internet-facing systems, exposed services, forgotten assets, look-alike domains.
- [ ] Vulnerabilities, prioritised by exploitability (known-exploited lists) and exposure, not just CVSS.
- [ ] Cloud and SaaS misconfigurations (SOP-56, SOP-57).
- [ ] Identity exposure: over-permissioned accounts, weak MFA, attack paths to admin.
- [ ] Attack paths: how a foothold could chain to a crown jewel.

## 5. Prioritise by real risk

| Weak prioritisation | CTEM prioritisation |
|---|---|
| Fix all criticals by CVSS | Fix what is exploitable and exposed, near crown jewels, first |
| Count of open findings | Number of real attack paths closed |
| Internal and external treated the same | Internet-facing and reachable weighted higher |

## 6. Validate before you chase

- [ ] Confirm an exposure is actually reachable and exploitable before treating it as urgent (attack-path analysis, BAS, testing).
- [ ] This stops the team drowning in theoretical findings and focuses effort where an attacker could really go.

## 7. Mobilise and track

- [ ] Each prioritised exposure has an owner and a due date.
- [ ] Track reduction over time: attack paths closed, exposure of crown jewels reduced.
- [ ] Report exposure trend to leadership, not just a vulnerability count.

## 8. The SOC's part

The SOC feeds CTEM: what is being attacked, which exposures are exploited in the wild, and detection for the techniques that target your exposures. CTEM feeds the SOC: where to watch most closely.

## 9. Review

Reviewed every 12 months.
