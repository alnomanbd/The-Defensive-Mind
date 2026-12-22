---
id: PB-40
title: Website Defacement
owner: SOC Lead
audience: SOC analyst (L2), web and application teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when your website is defaced: its content is changed by an attacker. It is visible and embarrassing, but the real question is how they got in and what else they reached.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-40 |
| **Default severity** | High; it is a public compromise, and the entry may lead deeper |
| **Escalate to Critical when** | The same access reached data, a database, or internal systems |
| **MITRE ATT&CK** | T1491 Defacement, T1491.002 External Defacement, T1190 Exploit Public-Facing Application, T1505.003 Web Shell |
| **Typical alerts** | The website shows unexpected or malicious content, a report from staff or the public, file integrity change on the web server, a monitoring alert on the page content |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Defacement replaces or alters a website's content, usually to make a statement or for notoriety. It is visible and damages reputation, but the important point is the same as any web compromise: how did the attacker get the access to change the site, and what else could they reach (a web shell, the database, internal systems)? Success for the defender: the site is restored, the entry is found and closed, and the full extent of the compromise is investigated, not just the visible page.

## 2. Triggers and detection

| Signal | Source |
|:---|:---|
| The website shows unexpected or malicious content | Monitoring, reports |
| File integrity change on the web server | FIM |
| A web shell or new files in the web root | EDR, FIM |
| Unusual admin or CMS activity before the change | Application and access logs |

## 3. Triage (first 15 to 30 minutes)

- [ ] What changed, and on which site and server?
- [ ] How did they change it: a web vulnerability, stolen CMS or admin credentials, a web shell?
- [ ] What else could that access reach (database, files, internal)?
- [ ] Preserve the defaced state as evidence before restoring.

Decision: defacement confirmed, High; the access reached data or internal systems, Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| How did they get in? | Web access and application logs before the change; exploited paths; credential use |
| Is there a web shell or backdoor? | Web root files, EDR (see PB-10) |
| What else did they reach? | Database access, outbound connections, internal movement |
| What data could be exposed? | What the compromised access or app can reach |

## 5. Containment

| Action | Owner |
|:---|:---|
| Take the page down or restore from a clean backup (after preserving evidence) | Web team |
| Remove any web shell or backdoor (PB-10) | Server team |
| Reset compromised CMS and admin credentials; revoke sessions | Identity, web team |
| Block the attacker's source | SOC |

## 6. Eradication and recovery

- [ ] Rebuild the server if a shell ran or deeper access is suspected.
- [ ] Fix the entry: patch the web app, fix the vulnerability, enforce MFA on the CMS and admin.
- [ ] Rotate secrets the server could reach.
- [ ] Restore the site and verify integrity.
- [ ] Monitor for 30 days.

## 7. Communication

Web and application teams; SOC lead; CISO and communications if public-facing reputation is affected; legal and privacy if data was reached.

## 8. Evidence to keep

The defaced content (screenshot and files), web and application logs for the entry window, any web shell, and the host timeline.

## 9. Lessons learned

How did the attacker get the access to change the site? Was the CMS patched and MFA-protected? Was it only the page, or deeper? Detections to add: web root file integrity, web shell behaviour, CMS admin anomalies.
