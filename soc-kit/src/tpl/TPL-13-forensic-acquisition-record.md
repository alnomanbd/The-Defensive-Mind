---
id: TPL-13
title: Forensic Acquisition Record
owner: Incident Responder (L3)
used: One record per acquisition (memory, disk or triage collection)
summary: The record of how a forensic image or collection was made, so the acquisition is repeatable and defensible. Pairs with the chain of custody form (TPL-12).
---
## 1. Acquisition details

| Field | Entry |
|---|---|
| Acquisition ID | [CASE-NNNN-ANN] |
| Related incident | [INC-YYYY-NN] |
| Source system | [host name, role, owner] |
| What was acquired | [memory / full disk / triage package] |
| Reason | [why this acquisition was needed] |
| Authorised by | [name, role] |

## 2. Source system state

| Field | Entry |
|---|---|
| Powered on or off at acquisition | [on / off] |
| Isolated | [yes / no, method] |
| Operating system | [ ] |
| Disk or memory size | [ ] |
| Write blocker used (disk) | [yes / no, type] |

## 3. Method

| Field | Entry |
|---|---|
| Date and time started (UTC) | [ ] |
| Date and time finished (UTC) | [ ] |
| Tool and version | [for example FTK Imager, dc3dd, WinPmem, AVML, KAPE, UAC] |
| Acquired by | [name, role] |
| Output format and location | [raw, E01, lime; encrypted store path] |

## 4. Integrity

| Field | Entry |
|---|---|
| SHA-256 of the image or collection | [hash] |
| Hash verified against source (where possible) | [yes / no / not applicable] |
| Verification method | [ ] |

> NOTE: Record the exact tool and version. If the acquisition is ever questioned, you must be able to show how it was made and that the image matches the source.

## 5. Notes

[Anything unusual: errors, bad sectors, partial acquisition, decisions made. Record it honestly; gaps and problems noted now are defensible, surprises later are not.]

## 6. Linked records

- Chain of custody form (TPL-12) for this item.
- Any analysis report produced from this acquisition.
