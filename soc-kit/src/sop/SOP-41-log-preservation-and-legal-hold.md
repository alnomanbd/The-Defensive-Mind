---
id: SOP-41
title: Log Preservation and Legal Hold
owner: Incident Responder (L3)
audience: L2 and L3 analysts, legal, IT
review: Every 12 months
summary: How to preserve logs and data that might otherwise rotate away or be deleted, and how to apply a legal hold, so evidence survives for the investigation and any legal action.
---
## 1. Purpose

Logs rotate and data gets deleted on schedule. During an incident, that routine deletion can destroy the evidence you need. This procedure preserves the relevant data quickly, and applies a legal hold where the matter may lead to legal action.

> WARNING: Many logs have short retention (sometimes days). The moment an incident is suspected, identify and preserve the relevant logs before they rotate away. A gap caused by normal rotation can leave you unable to show how the attacker got in.

## 2. Scope

Preserving logs and data, and applying legal holds, for incidents at [ORGANISATION].

## 3. What to preserve

- [ ] Logs for the affected systems and the incident window, plus a margin before and after.
- [ ] Short-retention sources first: cloud audit logs, some firewall and proxy logs, endpoint logs.
- [ ] Mailboxes, files and accounts relevant to the incident.
- [ ] Backups that might be needed and could age out.
- [ ] Anything a regulator, insurer or court might later require.

## 4. Procedure

### 4.1 Preserve fast

1. Identify the relevant sources and time window as soon as the incident is suspected.
2. Export or copy the logs to a preservation store before they rotate.
3. Extend retention on the live sources where you can, so you do not lose ongoing data.
4. Hash preserved exports and record them (SOP-36).

### 4.2 Apply a legal hold

A legal hold suspends normal deletion of specific data because it may be needed for legal action.

- [ ] Legal decides when a legal hold is needed; the SOC raises it when a matter may become legal.
- [ ] Identify the custodians and data in scope (mailboxes, files, logs, systems).
- [ ] Apply the hold through the platform's legal hold or retention feature.
- [ ] Record what is held, from when, and why.
- [ ] Do not delete or alter held data until legal releases the hold.

> NOTE: Once a legal hold is in place, routine deletion of the held data must stop, including automated clean-up jobs. Deleting held data, even by an automated process nobody switched off, can have serious legal consequences.

## 5. Storage and integrity

- [ ] Store preserved data on dedicated, access-controlled storage.
- [ ] Keep it unaltered; analyse copies.
- [ ] Record chain of custody for anything that may be evidence (SOP-36).

## 6. Release

- [ ] A legal hold is released only by legal, in writing.
- [ ] Record the release and return the data to normal retention.

## 7. Review

Reviewed every 12 months.
