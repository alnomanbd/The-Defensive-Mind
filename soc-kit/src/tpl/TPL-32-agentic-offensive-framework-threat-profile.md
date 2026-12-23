---
id: TPL-32
title: Agentic Offensive Framework Threat Profile
owner: Threat Intelligence with the SOC Lead
classification: Internal
used: Reference, reviewed quarterly and when a new framework appears
summary: A reference profile of AI-driven, agentic offensive frameworks (ARTEX, HexStrike, Villager, XBOW class): how they work, what they leave in your logs, and how [ORGANISATION] detects and defends against them. This is a standing reference and the baseline for the behavioural hunts and detections.
---
## 1. What these frameworks are

An agentic offensive framework is software that runs an attack with an AI in the loop instead of a person at a keyboard. A planner agent decides the next step; worker agents run real offensive tools and feed results back; the loop repeats. The operator sets a goal and scope, and the framework carries out recon, exploitation and (in some) lateral movement on its own.

| Framework | Nature | Note |
|---|---|---|
| ARTEX | Open-source multi-agent framework (Go), planner plus worker agents | Published by an independent developer; later seen in real attacks |
| HexStrike | Orchestration layer exposing many tools over MCP to whatever AI the operator uses | No model of its own; wraps around 150-plus tools |
| Villager | AI pentest framework driving an attack chain end to end | Uses an external LLM to automate steps |
| XBOW | Autonomous vulnerability-finding system | Reported to have submitted large numbers of findings on a bug-bounty platform |

> NOTE: The names change; the pattern does not. Profile the behaviour (an AI chaining tools at machine speed), not the specific product, because new frameworks appear and old ones are renamed or removed.

## 2. Why they matter to the defender

- Speed: recon to a working exploit in minutes; a newly disclosed CVE weaponised within hours.
- Breadth: many assets attacked in parallel by one operator.
- Cheap change: source, payload and tooling rotate cheaply, so indicator-based blocking goes stale fast.
- Full chains: some go beyond finding a hole to exploiting it and moving, with no human pause between steps.

## 3. What they leave in your logs (the fingerprint)

| Observable | Where you see it |
|---|---|
| Many distinct tools or techniques from one source in minutes | SIEM correlation across web, WAF, IDS |
| Reconnaissance immediately followed by a targeted exploit, same source | Web, WAF, IDS, netflow |
| Exploit attempts within hours of a CVE disclosure | WAF, IDS, app logs joined to CVE feeds |
| Request bursts paced evenly just under the rate limit (a noise governor) | WAF, proxy, app logs |
| An authenticated action from a source that was scanning moments earlier | Identity and app logs |
| The same tempo against many of your assets at once | SIEM, across the estate |

> NOTE: The fingerprint is velocity and chaining, not a signature. One source doing, in minutes, what a human would take hours or days to do is the tell. This is exactly what SOP-69 is built to detect.

## 4. Two defensive truths

1. Blocking the indicator is not enough. The framework returns from a new source with the same stolen credential or token, so you must revoke the credential at the same time you block the source (PB-47, SOP-71).
2. The exposure window is the real battleground. These frameworks win when a known CVE sits unpatched on an internet-facing asset for days. Shrinking that window to hours (SOP-68) removes their best path.

## 5. How [ORGANISATION] detects and defends

| Control | Document |
|---|---|
| Behavioural and velocity detection rules | SOP-69 |
| Rapid exposure and emergency patching of the internet-facing edge | SOP-68 |
| Machine-speed auto-containment for high-confidence signals | SOP-71 |
| The response playbook when an agentic attack is detected | PB-47 |
| Hardening your own AI agents so they are not turned against you | SOP-70 |
| Deception (honeytokens, canaries) that automated tools trip quickly | SOP-58, PB-45 |
| Continuous exposure management so little is left exposed | SOP-60 |

## 6. Hunting hypotheses

- [ ] Is any single source generating an abnormal breadth of distinct techniques against one asset in a short window?
- [ ] Did any exploit attempt land within hours of a CVE disclosure for software we run?
- [ ] Are there request patterns paced evenly just under our rate limits?
- [ ] Did any source pivot from scanning to authenticated access on the same asset?
- [ ] Is the same tempo visible against several of our internet-facing assets at once?

## 7. Keeping this profile current

- [ ] Review quarterly and whenever a new agentic framework is reported.
- [ ] Add the behaviour of any new framework to the fingerprint table, not just its name.
- [ ] Feed any new observable into SOP-69 as a detection and into the hunt library.

## 8. Sources and further reading

Vendor and researcher reporting on agentic offensive frameworks and autonomous AI attacks (for example Elastic Security Labs on agentic framework detection, Check Point on HexStrike, and independent analyses of ARTEX, Villager and XBOW). Treat vendor figures (such as exploitation-time claims) as indicative, not verified. Keep the citations with [ORGANISATION]'s own copy when this profile is adapted.
