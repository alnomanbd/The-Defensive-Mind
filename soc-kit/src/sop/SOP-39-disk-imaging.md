---
id: SOP-39
title: Disk Imaging
owner: Incident Responder (L3)
audience: L3 analysts, forensic responders
review: Every 12 months
summary: How to make a forensic copy of a disk when a full image is needed, preserving integrity and chain of custody, for deep analysis or likely legal use.
---
## 1. Purpose

Sometimes triage is not enough and you need a full forensic copy of a disk: for deep analysis, or because the case may go to court. This procedure makes a verifiable disk image that preserves the original and its integrity.

> NOTE: A full disk image is slow and large. For most incidents, a triage collection (SOP-37) answers the question faster. Image a full disk when you need everything, when a triage is not enough, or when the case is likely to reach a tribunal or court.

## 2. Scope

Forensic disk imaging of physical, virtual and cloud systems for [ORGANISATION].

## 3. When to image a full disk

- [ ] The case may lead to legal action and needs a complete, defensible copy.
- [ ] Deep analysis needs deleted files, slack space or full timelines.
- [ ] Triage did not answer the question.

## 4. Approach by system type

| System | Approach |
|---|---|
| Physical laptop or desktop | Write-blocked image with FTK Imager, Guymager or dc3dd; or a triage collection if a full image is not needed |
| Virtual machine | Snapshot the disk and export it; record the snapshot ID |
| Cloud instance | Disk snapshot, then create a volume from it in an isolated forensic account |

## 5. Procedure

### 5.1 Prepare

- [ ] Confirm authorisation.
- [ ] Prepare external storage larger than the source disk.
- [ ] Use a write blocker for physical disks, so the original is not changed.

### 5.2 Image with hashing

Linux example, imaging a disk with hashing to external storage:

```bash
sudo dc3dd if=/dev/sdb of=/mnt/evidence/case1042/laptop01.dd hash=sha256 log=/mnt/evidence/case1042/laptop01.log
```

- [ ] The tool hashes the image as it is made.
- [ ] Verify the image hash matches the source.

### 5.3 Record

- [ ] Record the image in the chain of custody (SOP-36): source, tool and version, time, hash, storage.
- [ ] Keep the original untouched; analyse a verified copy.

## 6. Analysis

Analyse a working copy of the image, never the original or the source disk. Build a timeline (Plaso, Timesketch), and examine files, registry, logs and deleted data as the case needs.

## 7. Care for legal cases

- [ ] Maintain a strict chain of custody; a gap can make the evidence worthless.
- [ ] Use write blockers and verified hashes so integrity is provable.
- [ ] Consider an outside forensic firm for cases likely to reach court.

## 8. Review

Reviewed every 12 months.
