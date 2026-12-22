---
id: SOP-67
title: Linux Host Compromise Investigation
owner: Incident Responder (L3)
audience: L2 and L3 analysts, forensic responders
review: Every 12 months
summary: How to investigate a compromised Linux or Ubuntu host or server end to end: what to collect, which artefacts answer which question, what an attacker leaves behind, and what to report.
---
## 1. Purpose

When a Linux or Ubuntu machine, server or endpoint is compromised, this procedure takes you from "we think this host is compromised" to a clear answer: how they got in, what they did, what they took, and whether they are still there. It names the artefacts, the tools and what to report.

## 2. Scope

Investigating a compromised Linux or Ubuntu endpoint or server for [ORGANISATION].

## 3. First moves (preserve before you analyse)

- [ ] Isolate the host (network containment) while keeping it powered on if memory is in scope.
- [ ] Capture memory if in scope, before any reboot (AVML or LiME) (SOP-38).
- [ ] Collect a triage package (UAC, or Velociraptor) (SOP-37).
- [ ] Hash everything and record chain of custody (SOP-36).
- [ ] Use trusted tools from external media; do not trust the host's own binaries, which an attacker may have replaced.

> WARNING: On a compromised Linux host, the attacker may have replaced system binaries (ls, ps, netstat) or installed a rootkit, so the host can lie to you. Prefer collecting artefacts for offline analysis and corroborate live output; a rootkit hides processes, files and connections from the host's own tools.

## 4. The artefacts, and what each answers

| Question | Artefacts |
|---|---|
| Who logged on, when, from where? | /var/log/auth.log or /var/log/secure, wtmp/btmp/lastlog (last, lastb), SSH logs |
| What commands ran? | Shell history (~/.bash_history, ~/.zsh_history, root's), auditd logs, sudo logs |
| Persistence? | cron (/etc/cron*, /var/spool/cron, crontab -l), systemd units and timers, /etc/rc.local, shell profile files (.bashrc, .profile), SSH authorized_keys, LD_PRELOAD |
| New or changed accounts? | /etc/passwd, /etc/shadow, /etc/group, /etc/sudoers and sudoers.d |
| What is running and connecting? | ps, /proc, ss or netstat, lsof, open sockets (corroborate, do not trust blindly) |
| Files touched or dropped? | Timestamps (find -newer, -mtime), /tmp, /var/tmp, /dev/shm, hidden files and dot-directories |
| Privilege escalation | SUID and SGID binaries (find / -perm -4000), sudo misuse, exploited services |
| Web or app compromise | Web server logs, web shells in web roots, application logs |
| Credential theft | Access to /etc/shadow, SSH keys, history with passwords, cloud credential files (.aws, .kube) |
| Command and control | Outbound connections, DNS, reverse shells in cron or services (corroborate with network logs) |
| Rootkit or tampering | Unexpected kernel modules (lsmod), replaced binaries (package verification), hidden processes |
| Did they clear logs? | Gaps or truncation in /var/log, missing history, timestamps that do not fit |

## 5. Tools for Linux forensics

| Need | Tool |
|---|---|
| Triage collection | UAC (Unix-like Artifacts Collector), Velociraptor |
| Memory | AVML, LiME; analyse with Volatility 3 |
| Timeline | Plaso into Timesketch; mactime from The Sleuth Kit |
| Filesystem | The Sleuth Kit, Autopsy |
| Rootkit and integrity | chkrootkit, rkhunter, package verification (dpkg --verify, rpm -Va) |
| Analysis environment | SIFT or Tsurugi for offline analysis |

## 6. The investigation workflow

### 6.1 Build a timeline

1. Collect the artefacts (UAC) and build a filesystem and log timeline offline (Plaso, mactime).
2. Anchor on the known event and work outward.
3. Find the first and the most recent attacker activity.

### 6.2 Answer the core questions, in order

- [ ] How did they get in? SSH brute force then success, an exploited internet-facing service, a web shell, a stolen key.
- [ ] What did they run? Shell history, auditd, process artefacts.
- [ ] Did they gain root? SUID abuse, sudo, a kernel exploit, a new privileged account.
- [ ] Did they persist? cron, systemd, authorized_keys, rc.local, profile files.
- [ ] Did they move laterally? Outbound SSH, keys used, connections to other hosts.
- [ ] What did they take? Files staged, archives, outbound transfers, database dumps.
- [ ] Are they still here? Live connections, suspicious processes, active persistence.

### 6.3 Pivot off the host

Sweep the indicators found (accounts, keys, IPs, hashes, web shell hashes) across the environment to find the full scope (SOP-32).

## 7. What to find, as a DFIR analyst

- [ ] Initial access vector and time.
- [ ] Accounts used, created or escalated; any key added to authorized_keys.
- [ ] Execution: commands and tools the attacker ran.
- [ ] Persistence: cron, systemd, keys, profile files, rc.local.
- [ ] Privilege escalation method.
- [ ] Lateral movement to and from this host.
- [ ] Data accessed, staged or exfiltrated.
- [ ] Rootkits, replaced binaries, log clearing.
- [ ] Dwell time and whether access remains.

## 8. What goes in the report

Use the DFIR Investigation Report (TPL-31): the host and its role, the timeline, entry vector, what they did (execution, privilege, persistence, lateral movement, exfiltration), indicators, rootkit or tampering found, dwell time, whether access remains, evidence collected with hashes, and recommended remediation (rebuild from a known-good image, rotate all secrets the host held, close the entry).

> NOTE: A Linux server that held credentials, SSH keys or cloud keys must have all of them rotated after a confirmed compromise, and is best rebuilt rather than cleaned, because a hidden rootkit or backdoor is hard to be sure you have removed.

## 9. Review

Reviewed every 12 months.
