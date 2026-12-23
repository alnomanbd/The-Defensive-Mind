---
id: PB-47
title: Autonomous and Agentic Attack Detected
owner: SOC Lead
audience: SOC analyst (L2 and L3), incident lead
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when the attacker is not a person at a keyboard but an AI-driven, agentic framework (for example ARTEX, HexStrike, Villager, XBOW class) that chains reconnaissance, exploitation and lateral movement at machine speed. The defence is to match that speed: contain fast, and revoke credentials at the same time as blocking the source.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-47 |
| **Default severity** | High; machine-speed attacks compress the time you have to act |
| **Escalate to Critical when** | Exploitation of an internet-facing asset succeeds, or lateral movement, credential access or data access follows |
| **MITRE ATT&CK** | T1595 Active Scanning, T1590 Gather Victim Network Information, T1190 Exploit Public-Facing Application, T1210 Exploitation of Remote Services, T1078 Valid Accounts |
| **Typical alerts** | Many tools or techniques fired against one asset in minutes, exploitation attempt within hours of a CVE disclosure, high-tempo recon then an exploit on the same source, bursts of requests paced just under rate limits |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

An agentic offensive framework is an AI that runs the attack itself. A planner decides the next step and worker agents run real tools (scanners, exploit kits, credential tools) and feed results back, looping without a human in the loop. Public examples include ARTEX, HexStrike, Villager and XBOW. The practical difference from a human attacker is speed and breadth: it can go from recon to a working exploit in minutes, and weaponise a newly disclosed CVE within hours. Two defensive truths follow. First, signature and IOC blocking goes stale fast, because the framework changes source, payload and tooling cheaply; you must detect the behaviour (tempo, breadth), not the indicator. Second, blocking the source IP is not containment on its own: the framework comes back from a new source using the same stolen credential or token, so you must revoke the credential at the same moment you block the source. Success for the defender: the attack is contained faster than it can pivot, the credentials and sessions it touched are revoked, and the exposure it was aiming at is closed.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Many tools or techniques against one asset in a short window | SIEM correlation (see SOP-69) |
| An exploit attempt within hours of a CVE being disclosed | WAF, IDS, web and app logs, threat intel |
| High-tempo reconnaissance followed by an exploit from the same source | Web, WAF, IDS, netflow |
| Request bursts paced just under the rate limit | WAF, proxy, app logs |
| An authenticated action from a source that was scanning minutes earlier | Identity, app and sign-in logs |

> NOTE: You usually see this as velocity, not as a known-bad indicator. The clue is that one source, in minutes, does what a human would take hours or days to do. SOP-69 holds the behavioural detection rules that fire on this.

## 3. Triage (first 15 to 30 minutes, treat the clock as short)

- [ ] What asset is the target, and is it internet-facing?
- [ ] Is this still only recon or probing, or has an exploit attempt landed?
- [ ] What is the tempo: how many distinct actions from this source, in how many minutes?
- [ ] What credential, token or session, if any, has the source used successfully?
- [ ] Is a relevant CVE newly disclosed for this asset (patch not yet applied)?

Decision: active, high-tempo attack on an internet-facing asset, High; any successful exploit, authentication or lateral movement, Critical, invoke the major incident process (SOP-42).

> WARNING: Do not spend the first 30 minutes gathering perfect evidence. An agentic attack pivots while you investigate. Contain first on reasonable suspicion (block and revoke), then investigate from a safe position. You can refine scope after you have stopped the clock.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| How far did it get: recon, exploit, foothold, or movement? | Web, WAF, IDS, endpoint (EDR), identity logs |
| What exposure did it use (CVE, weak auth, exposed service)? | Vulnerability data, asset inventory, the target's own logs |
| What credentials, tokens or keys did it touch or obtain? | Identity, secrets, cloud and app logs |
| Did it move laterally or call internal services? | EDR, east-west netflow, cloud control-plane logs |
| Is the same tempo hitting other assets in parallel? | SIEM, across all internet-facing assets |

## 5. Containment (do these together, not in sequence)

| Action | Owner |
|:---|:---|
| Block the source at the edge (WAF, firewall), but do not stop here | SOC |
| Revoke every credential, token, session and key the source used or may have obtained | Identity and SOC, at the same time as the block |
| Isolate any host the attack reached a foothold on (SOP-19) | SOC |
| Rate-limit or take the exploited service offline if it is still being hit | Application or platform team |
| Apply the emergency patch or a virtual patch (WAF rule) for the exploited CVE (SOP-68) | Platform team |
| Watch for the attack returning from a new source against the same target | SOC |

> WARNING: Blocking the IP alone is not containment. The framework reconnects from a new address and reuses the same stolen credential or token. The block and the credential revocation must happen together, or you have only slowed it down.

## 6. Eradication and recovery

- [ ] Confirm the exploited exposure is closed (patched or virtually patched), not just blocked at the edge.
- [ ] Confirm every credential and session the attack touched is revoked and reissued.
- [ ] Remove any persistence, tool or account the attack created on reached hosts (follow the matching playbook, for example PB-10 web shell, PB-21 credential dumping, PB-19 lateral movement).
- [ ] Shorten the exposure window going forward: raise the emergency patch SLA for internet-facing assets (SOP-68).
- [ ] Add or tune the behavioural detections that would have caught it sooner (SOP-69).
- [ ] Monitor the target and the touched accounts for 30 days.

## 7. Communication

Incident lead and CISO for any successful exploit; the asset and platform owners for patching; identity team for revocation. If the exploited CVE is widely targeted, issue an internal advisory (TPL-17) so other teams patch before they are hit.

## 8. Evidence to keep

The full request timeline from the source (showing the tempo), the exploited CVE and the asset state, the credentials and sessions touched, and the containment actions with timestamps. The tempo itself is evidence: record how many actions in how many minutes.

## 9. Lessons learned

How long from first recon to exploit, and how long from detection to containment? Did IOC blocking alone let it return? Was the exploited asset missing a patch that was available? Would a behavioural rule (SOP-69) have fired earlier? Was the exposure window (SOP-68) longer than the attacker needed? See TPL-32 for the threat profile of the agentic frameworks this playbook defends against.
