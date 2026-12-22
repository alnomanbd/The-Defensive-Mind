---
id: TPL-27
title: SOC Tool Access Request
owner: SOC Manager
used: Per access request to a SOC tool
summary: A short form to request, approve and record access to the SOC's own tools, which are powerful, so access stays least-privilege, approved and reviewed.
---
## 1. Request

| Field | Entry |
|---|---|
| Request ID | [ACC-YYYY-NN] |
| Person | [name, role] |
| Date | [ ] |
| Tool | [SIEM / EDR / SOAR / case system / threat intel platform] |
| Level requested | [read-only / analyst / engineer / admin] |
| Reason | [why this level is needed] |

## 2. Review

| Field | Entry |
|---|---|
| Is this the least level needed? | [yes / no] |
| MFA required and in place? | [yes] |
| Approved by | [SOC manager or role] |
| Approved date | [ ] |

> WARNING: SOC-tool access, especially EDR and SOAR admin, is among the most powerful in the organisation. Grant the least level needed, protect it with strong MFA, and review it regularly. An attacker who reaches these tools can turn your defences against you.

## 3. Grant

| Field | Entry |
|---|---|
| Granted by and date | [ ] |
| Review date | [every 6 months, admin every 3] |

## 4. Removal

| Field | Entry |
|---|---|
| Removed on (leaver or role change) | [ ] |
| Removed by | [ ] |
