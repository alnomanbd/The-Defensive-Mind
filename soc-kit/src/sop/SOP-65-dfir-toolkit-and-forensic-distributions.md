---
id: SOP-65
title: DFIR Toolkit and Forensic Distributions
owner: Incident Responder (L3)
audience: L2 and L3 analysts, forensic responders
review: Every 12 months
summary: The free tools and ready-made forensic Linux distributions a DFIR responder uses, what each is for, and how to set up a safe analysis environment. A reference for the acquisition and analysis SOPs.
---
## 1. Purpose

Digital forensics and incident response (DFIR) runs on a toolkit. This document lists the free tools and the ready-made forensic distributions, says what each is for, and sets how to build a safe analysis environment, so a responder reaches for the right tool and works without contaminating evidence or infecting themselves.

> WARNING: Build the analysis environment before you need it. Keep forensic and malware analysis systems isolated, with snapshots, and never analyse a live sample or image on a production or networked machine you care about.

## 2. Scope

The DFIR toolkit for [ORGANISATION]: acquisition, analysis, and the distributions that bundle them.

## 3. Forensic distributions (ready-made toolkits)

A forensic distribution is a Linux build that comes with DFIR tools installed and configured. Use one so you are not assembling tools under pressure.

| Distribution | Best for | Notes |
|---|---|---|
| SANS SIFT Workstation | General forensics and timelines | Ubuntu-based; strong for Plaso, Sleuth Kit, filesystem and timeline work |
| REMnux | Malware analysis | Purpose-built for reverse engineering and examining malicious files; pairs well with a sandbox |
| Tsurugi Linux | Full DFIR and OSINT | A broad forensic distribution with acquisition, analysis and triage tools |
| CSI Linux | Investigation and OSINT | Investigation-focused, with DFIR and open-source intelligence tooling |
| CAINE | Live forensics and imaging | Italian forensic live distro with write-blocking defaults |
| Kali Linux (Forensics mode) | Mixed offensive and forensic use | Boot in forensic mode to avoid touching the host disk; broad tool set |

- [ ] Keep at least one analysis distribution ready as a virtual machine with snapshots.
- [ ] For malware, keep REMnux plus an isolated detonation sandbox.
- [ ] For host and timeline forensics, SIFT or Tsurugi covers most needs.

## 4. Acquisition tools

| Need | Tools |
|---|---|
| Memory capture | WinPmem (Windows), AVML and LiME (Linux), Magnet RAM Capture (free) |
| Disk imaging | FTK Imager (free), Guymager, dc3dd, dd with hashing |
| Triage collection | KAPE (Windows), UAC (Linux and Unix), CyLR, Velociraptor (fleet) |
| Write blocking | Hardware write blockers; forensic distros that mount read-only |

## 5. Analysis tools

| Area | Tools |
|---|---|
| Timelines | Plaso (log2timeline), Timesketch, Hayabusa and Chainsaw (Windows event logs) |
| Filesystem | The Sleuth Kit, Autopsy, MFTECmd and the Eric Zimmerman tools (Windows artefacts) |
| Memory | Volatility 3, MemProcFS |
| Windows artefacts | Eric Zimmerman tools (prefetch, shimcache, amcache, registry, LNK, jump lists) |
| Registry | Registry Explorer, RegRipper |
| Browser and app | Hindsight (browser), various artefact parsers |
| Malware | REMnux tools, YARA, strings, a sandbox (local or online for non-sensitive files) |
| Carving and files | foremost, binwalk, exiftool |
| Network | Wireshark, Zeek, tshark, NetworkMiner |

## 6. Building a safe analysis environment

- [ ] Use isolated virtual machines with snapshots you can roll back.
- [ ] No path from the analysis environment to production or the internet you care about.
- [ ] Keep an evidence store: dedicated, encrypted storage, access limited to the investigation team.
- [ ] Keep tools and distros updated, but freeze a known-good build for case work.
- [ ] Verify tool integrity (hashes) so your tools themselves are trusted.

## 7. Choosing a tool

| Situation | Reach for |
|---|---|
| Fast triage across many hosts | Velociraptor |
| One Windows host, deep artefacts | KAPE to collect, Eric Zimmerman tools to analyse |
| One Linux host | UAC to collect, manual and SIFT tools to analyse |
| Memory analysis | Volatility 3 on the captured image |
| Malware | REMnux plus an isolated sandbox |
| Building a timeline | Plaso into Timesketch, or Hayabusa and Chainsaw for Windows logs |

## 8. Related documents

- Evidence Collection and Chain of Custody (SOP-36)
- Live Response and Triage Collection (SOP-37)
- Memory Acquisition (SOP-38), Disk Imaging (SOP-39)
- Windows Host Compromise Investigation (SOP-66), Linux Host Compromise Investigation (SOP-67)
- Malware Sample Handling and Sandbox Analysis (SOP-40)

## 9. Review

Reviewed every 12 months.
