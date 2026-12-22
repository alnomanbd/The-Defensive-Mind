---
id: SOP-38
title: Memory Acquisition
owner: Incident Responder (L3)
audience: L3 analysts, forensic responders
review: Every 12 months
summary: How to capture a memory (RAM) image from a live host before it is lost, with free tools, preserving the most volatile evidence for analysis.
---
## 1. Purpose

Memory holds the most volatile and often the most valuable evidence: running processes, network connections, injected code, decryption keys, and malware that never touches disk. It is lost on reboot. This procedure captures a memory image before that happens.

> WARNING: Memory is gone the moment the machine reboots or powers off. If memory is in scope, capture it first, before any reboot, reimage or disk work, and before isolation if isolation might restart the host. EDR network isolation keeps the host powered on, so it preserves memory.

## 2. Scope

Memory acquisition from live Windows and Linux hosts for [ORGANISATION], where memory evidence is in scope.

## 3. When to capture memory

- [ ] Malware that may run only in memory (fileless) is suspected.
- [ ] You need running processes, connections or injected code that disk will not show.
- [ ] A P2 or above incident where the host is a key part of the story.
- [ ] Before rebuilding or reimaging a compromised host.

## 4. Procedure

### 4.1 Prepare

- [ ] Confirm authorisation.
- [ ] Prepare external, clean storage large enough for the RAM size.
- [ ] Use a trusted acquisition tool run from external media where possible.

### 4.2 Capture

| Platform | Tool | Note |
|---|---|---|
| Windows | WinPmem | Writes a raw memory image |
| Linux | AVML, or LiME | Captures to a chosen path |
| Cloud VM | Provider snapshot plus in-guest capture | Snapshot the instance; capture memory in-guest if possible |

Windows example, to external media:

```bat
winpmem_mini_x64.exe E:\Case1042\WS-0142\memory.raw
certutil -hashfile E:\Case1042\WS-0142\memory.raw SHA256
```

Linux example:

```bash
sudo ./avml /mnt/evidence/case1042/srv-web01/memory.lime
sha256sum /mnt/evidence/case1042/srv-web01/memory.lime
```

### 4.3 Record

- [ ] Hash the image (SHA-256) at capture.
- [ ] Record it in the chain of custody (SOP-36): host, tool and version, time, hash, storage.

## 5. Analysis

Analyse the image with Volatility 3 or MemProcFS on a copy, not the original. Look for hidden processes, network connections, injected code, and known-bad indicators. Keep the original image untouched.

## 6. Limits and care

- [ ] Capturing memory changes a little of it; this is accepted and recorded.
- [ ] Do not analyse on the suspect host; move the image to an analysis system.
- [ ] For anything likely to reach court, consider a specialist forensic firm.

## 7. Review

Reviewed every 12 months.
