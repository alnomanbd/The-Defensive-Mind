---
id: SOP-58
title: Deception, Honeytokens and Canaries
owner: Detection Engineer (L3)
audience: Detection engineers, L2 and L3 analysts
review: Every 12 months
summary: How to plant deception (honeytokens, canary files, decoy systems) that a legitimate user never touches, so any interaction is a high-confidence sign of an intruder.
---
## 1. Purpose

Deception plants bait that no legitimate user should ever touch: a fake credential, a canary file, a decoy system. Because nobody has a reason to use it, any interaction is a strong, low-noise signal of an intruder. This procedure sets up deception and handles the alerts it produces.

> NOTE: The power of deception is its low false-positive rate. A real user has no reason to open a file called "passwords.xlsx" in an admin's folder or to use a credential that was never issued. An interaction with a well-placed decoy is one of the highest-confidence alerts a SOC can have.

## 2. Scope

Deception technology for [ORGANISATION]: honeytokens, canary files and documents, decoy credentials, and decoy systems.

## 3. Types of deception

| Type | What it is | Trips when |
|---|---|---|
| Honeytoken | A fake credential, API key or token, placed where an attacker would find it | It is used anywhere |
| Canary file or document | A tempting file (passwords, finance) that alerts when opened | It is opened or exfiltrated |
| Canary token | A tracked URL, DNS name or token embedded in a file or page | It is accessed |
| Decoy account | An unused account that looks valuable | Anyone logs into or targets it |
| Decoy system (honeypot) | A fake server or service | Anything connects to or probes it |

## 4. Placing deception well

- [ ] Put decoys where an attacker looks but a user does not: admin shares, credential stores, config files, directories.
- [ ] Make them believable: realistic names, plausible content.
- [ ] Keep an inventory of every decoy, so the SOC knows a trip is a decoy and not a real asset.
- [ ] Ensure no legitimate process or user touches them in normal operation.

## 5. Handling a deception alert

A deception trip is high-confidence. Treat it seriously and fast.

1. Confirm which decoy tripped and how (used, opened, accessed, from where).
2. Identify the entity (host, user, IP) that interacted with it.
3. Scope: this is likely an intruder already inside; investigate how they got there and what else they touched.
4. Escalate: a tripped honeytoken usually means a real compromise, not noise.

> WARNING: A tripped decoy usually means an attacker is already inside, because legitimate users do not touch decoys. Do not dismiss it as noise. Investigate it as a probable active intrusion and find how the attacker got to the point of finding the decoy.

## 6. Keep it maintained

- [ ] Keep the decoy inventory current so the SOC can tell a decoy trip from a real asset.
- [ ] Refresh decoys so they stay believable.
- [ ] Place new decoys as the environment changes.

## 7. Records

Record each deployed decoy and every trip, with the investigation.

## 8. Review

Reviewed every 12 months.
