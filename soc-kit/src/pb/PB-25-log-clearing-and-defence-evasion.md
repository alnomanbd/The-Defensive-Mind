---
id: PB-25
title: Log Clearing and Defence Evasion
owner: SOC Lead
audience: SOC analyst (L2/L3)
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker tries to hide: clearing logs, disabling security tools, or tampering with monitoring. These actions are both evidence destruction and a strong sign of a real, serious intrusion.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-25 |
| **Default severity** | High; defence evasion means a capable attacker is active |
| **Escalate to Critical when** | It accompanies a confirmed compromise of a server, domain or the SOC's own tools |
| **MITRE ATT&CK** | T1070 Indicator Removal, T1070.001 Clear Windows Event Logs, T1562 Impair Defenses, T1562.001 Disable or Modify Tools, T1070.004 File Deletion |
| **Typical alerts** | Security event log cleared (1102), EDR agent disabled or uninstalled, audit logging turned off, antivirus stopped, a gap in logs, timestomping |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Clearing logs, disabling the EDR or antivirus, turning off audit logging, or tampering with timestamps are how an attacker covers their tracks. They are rarely benign: a capable adversary is active and trying to blind you. Treat defence evasion as a high-confidence sign of a real intrusion and move fast, because the attacker is destroying the evidence you need. Success for the defender: the evasion is caught, the host and account are contained, and you reconstruct what happened from the evidence that survives off-host.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Security event log cleared (1102) | Windows security |
| EDR or antivirus disabled, stopped or uninstalled | EDR health, endpoint management |
| Audit logging turned off (auditpol, cloud StopLogging) | Windows, cloud audit |
| A gap or truncation in logs | SIEM, log health |
| Timestomping (file timestamps altered) | EDR, forensic artefacts |

**False positives:** legitimate maintenance, a planned agent upgrade, log rotation; confirm before dismissing.

## 3. Triage (first 15 to 30 minutes)

- [ ] What was cleared, disabled or tampered with, and on what?
- [ ] By whom, and does it match an approved change? Treat "no" as a strong red flag.
- [ ] Is this accompanying other suspicious activity?
- [ ] Is the host or account otherwise compromised?

Decision: no benign explanation, High, treat as an active intrusion; with other compromise signs, Critical.

> WARNING: Attackers clear logs and disable tools precisely when they are doing something they do not want seen. Do not dismiss log clearing or a disabled EDR as an IT glitch without confirming; it is one of the strongest signs of a real, active attacker.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What were they hiding? | Off-host logs (SIEM) for the window around the clearing, which the attacker could not reach |
| How did they get the access to do it? | Trace the foothold and privilege |
| What else did they do? | EDR and network data, other hosts |
| Is logging restored and complete? | Confirm the gap and what was lost |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the host | SOC |
| Disable and reset the account used | Identity team |
| Restore and protect logging and the EDR | SOC, endpoint team |

## 6. Eradication and recovery

- [ ] Rebuild the host; remove persistence.
- [ ] Re-enable and harden logging and the EDR; alert on their being disabled (self-monitoring).
- [ ] Forward logs off-host promptly so clearing the local log does not lose them.
- [ ] Monitor for 30 days.

## 7. Communication

SOC lead at once; CISO and the war room for a server, domain, or SOC-tool compromise.

## 8. Evidence to keep

The clearing or disable event, off-host logs for the window, the host timeline reconstructed from surviving evidence, and the account used.

## 9. Lessons learned

Were logs forwarded off-host so they survived clearing? Was the EDR being disabled alerted on? Detections to add: log cleared (1102), EDR or AV disabled, audit logging off, log source going silent.
