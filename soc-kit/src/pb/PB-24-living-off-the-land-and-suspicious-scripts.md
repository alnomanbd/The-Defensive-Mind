---
id: PB-24
title: Living off the Land and Suspicious Scripts
owner: SOC Lead
audience: SOC analyst (L2/L3)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker uses the system's own built-in tools (PowerShell, WMI, certutil, rundll32) and scripts instead of malware, to blend in with normal activity and evade antivirus.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-24 |
| **Default severity** | Medium to High depending on what the activity achieved |
| **Escalate to Critical when** | It leads to confirmed compromise, lateral movement or data theft |
| **MITRE ATT&CK** | T1059 Command and Scripting Interpreter, T1059.001 PowerShell, T1218 System Binary Proxy Execution, T1105 Ingress Tool Transfer, T1027 Obfuscated Files or Information |
| **Typical alerts** | Encoded or obfuscated PowerShell, certutil or bitsadmin downloading, rundll32 or regsvr32 running remote code, WMI used for execution, a script spawning from an office document |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Living off the land (LOLBins) means the attacker uses the operating system's own trusted tools and scripts instead of bringing malware, so antivirus sees nothing unusual and the activity blends in. The challenge is telling malicious use of a normal tool from legitimate admin work. Success for the defender: the malicious activity is confirmed and scoped, the host and account are contained, and the behaviour becomes a detection.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Encoded or obfuscated PowerShell (`-enc`, long base64) | Sysmon 1, PowerShell logs, EDR |
| certutil, bitsadmin, curl downloading files | EDR, Sysmon |
| rundll32, regsvr32, mshta running remote or odd code | EDR, Sysmon |
| WMI used for execution | Sysmon, WMI logs |
| A script interpreter spawned by an office app | EDR, Sysmon |

**False positives:** admin and deployment scripts, software installers, legitimate PowerShell automation.

## 3. Triage (first 15 to 30 minutes)

- [ ] What ran, with what command line, and on which host and account?
- [ ] Is it a known admin task, or does it look malicious (encoded, downloading, odd parent)?
- [ ] What did it do: download, execute, persist, connect out?
- [ ] Is it isolated, or part of a chain?

Decision: benign admin activity, close and consider tuning; malicious, scope it and treat the host as compromised.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What did the command do? | Decode the command line; follow the process tree |
| How did it start? | Parent process: phishing document, another script, remote execution |
| Did it download or connect out? | Network events, dropped files |
| Persistence or spread? | Tasks, services, further execution, other hosts |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the host | SOC |
| Disable and reset the account if compromised | Identity team |
| Block any downloaded tool and C2 | SOC |

## 6. Eradication and recovery

- [ ] Remove persistence and any downloaded tools; rebuild if needed.
- [ ] Close the entry (phishing, exploit).
- [ ] Harden: constrained-language PowerShell, script logging, application control, block or monitor risky LOLBins.
- [ ] Monitor for 30 days.

## 7. Communication

SOC lead; CISO if it led to a serious compromise.

## 8. Evidence to keep

The full command lines, the process tree, downloaded files and hashes, and the host timeline.

## 9. Lessons learned

Was PowerShell and script logging on? Could application control have stopped it? Detections to add: encoded PowerShell, LOLBin downloads, office apps spawning interpreters, WMI execution.
