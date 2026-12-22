---
id: PB-10
title: Web Shell
owner: SOC Lead
audience: SOC analyst (L2/L3), application and server teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when an attacker has planted a web shell, a malicious script in a web folder that lets them run commands on the server. It usually means the server is already compromised.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-10 |
| **Default severity** | High; Critical when commands ran, data was reached, or it spread |
| **Escalate to Critical when** | The web server ran attacker commands, reached internal systems or data, or a domain or cloud account was touched |
| **MITRE ATT&CK** | T1505.003 Web Shell, T1190 Exploit Public-Facing Application, T1059 Command and Scripting Interpreter, T1105 Ingress Tool Transfer |
| **Typical alerts** | New `.php`, `.jsp`, `.aspx` file in a web root, file integrity change, web server process spawning a shell, requests to an unusual script with `cmd=` parameters |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

A web shell is a small malicious script placed in a website's folder that lets the attacker run commands on the server through the web. It is both a sign the server is already compromised (through a web vulnerability, SOP-11 exploitation or weak credentials) and a foothold for more. Success for the defender: the shell and the way it got there are found, the server is contained and rebuilt, and every secret it could reach is rotated.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| New or modified script file in a web root | File integrity monitoring, EDR |
| Web server process (`w3wp.exe`, `php-fpm`, `java`, `nginx`) spawning `cmd`, `sh`, `powershell`, `whoami` | EDR, Sysmon |
| Requests to an odd script with command-like parameters | Web access logs, WAF |
| Known web shell strings in files | YARA, FIM |

**False positives:** a legitimate deployment adding files, an admin script, a developer test file.

## 3. Triage (first 15 to 30 minutes)

- [ ] Confirm it is a web shell: look at the file and its content (do not execute it).
- [ ] Did it run? Check EDR for the web server spawning shells and for commands executed.
- [ ] Which server, and what does it reach (internal network, databases, cloud credentials)?
- [ ] How did it get there (a web vulnerability, an upload flaw, stolen credentials)?
- [ ] Is there more than one shell? Attackers plant backups.

Decision: confirmed web shell, High at least; commands ran or data reached, Critical, open the war room (SOP-42).

## 4. Investigation

| Question | Where to look |
|:---|:---|
| How did they get in? | Web access logs before the shell appeared; upload endpoints; exploited paths |
| What did they run? | EDR process tree from the web server; shell history; commands |
| What did they reach? | Outbound connections, database access, internal connections, cloud metadata (169.254.169.254) |
| How many shells and where? | FIM and file search across web roots; hashes |
| What secrets could it read? | `.env`, config files, database and cloud credentials on the server |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate the server (weigh the outage) | SOC, infra, owner approves |
| Block the attacker's source IPs | SOC |
| Collect a copy of the shell and its hash, then remove it | Server team |
| Rotate every secret the server could read | Owners of each system |

## 6. Eradication and recovery

- [ ] Rebuild the server from a known-good image; do not "clean" a shelled server.
- [ ] Fix the entry: patch the web vulnerability, fix the upload flaw, reset stolen credentials.
- [ ] Block script execution and dot-files in web directories; remove write access where not needed.
- [ ] Scan for the shell's indicators across all web servers.
- [ ] Monitor for 30 days.

## 7. Communication

Application owner and server team at once; CISO and legal if data was reached. See Escalation and Communication.

## 8. Evidence to keep

The web shell file and hash, web access logs for the entry window, EDR timeline, and any commands and outbound connections.

## 9. Lessons learned

How did the attacker upload or write the shell? Was the web app patched and the upload path safe? Were secrets stored in the web root? Detections to add: web server spawning shells, new script files in web roots, requests with command parameters.
