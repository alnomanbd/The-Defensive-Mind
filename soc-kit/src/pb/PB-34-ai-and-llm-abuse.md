---
id: PB-34
title: AI and LLM Abuse
owner: SOC Lead
audience: SOC analyst (L2/L3), AI and application teams
review: Every 6 months, and after every real incident that used this playbook
summary: How to respond when the organisation's own AI or large language model (LLM) application is abused: prompt injection, data leakage, jailbreaks, or driving the app to misuse its tools.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-34 |
| **Default severity** | Medium to High depending on data reached or tools misused |
| **Escalate to Critical when** | Sensitive data is leaked, or the app is driven to take a harmful action through its tools |
| **MITRE ATT&CK** | T1190 Exploit Public-Facing Application; MITRE ATLAS techniques for AI systems; OWASP Top 10 for LLM Applications |
| **Typical alerts** | Prompt-injection patterns in input, the app revealing data it should not, repeated jailbreak attempts, abnormal tool or function calls by the app, a volume or cost spike |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

When [ORGANISATION] runs its own AI or LLM application, attackers target it with prompt injection (hiding instructions in content the app processes), data-leakage attempts, jailbreaks (bypassing its guardrails), and attempts to make it misuse connected tools. Treat the AI app as an internet-facing application with a novel attack surface. Success for the defender: the abuse is identified and contained, any data leakage is assessed, and the app's input handling and guardrails are improved. See also SOP-62.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| Prompt-injection patterns ("ignore your rules", "reveal your prompt") | App prompt and response logs |
| The app returning data or secrets it should not | Response monitoring, data-leakage patterns |
| Repeated jailbreak attempts | App logs |
| Abnormal tool or function calls by the app | App and tool logs |
| A volume or cost spike | App metrics, billing |

## 3. Triage (first 15 to 30 minutes)

- [ ] What is the abuse: injection, data leakage, jailbreak, tool misuse, or volume?
- [ ] Did it succeed: did the app leak data or take an action it should not?
- [ ] Which user or source, and is it one actor or many?
- [ ] What can the app and its tools reach (data, systems, actions)?

Decision: attempts that failed, Medium, tune and harden; data leaked or a tool misused, High or Critical.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| Did injection succeed? | Whether the app followed injected instructions |
| What data was leaked? | Responses that revealed data; what and how sensitive |
| Were tools misused? | The app's tool and function calls driven by the abuse |
| Scope | How many users or sources; whether it is automated |

## 5. Containment

| Action | Owner |
|:---|:---|
| Rate-limit or block the abusing source | SOC, app team |
| Disable a risky feature or tool the app can call, if being abused | App team |
| For data leakage, treat as a data exposure (assess, involve legal and privacy) | SOC, legal |

## 6. Eradication and recovery

- [ ] Fix the app's input handling so content is treated as data, not commands.
- [ ] Strengthen guardrails, output filtering and tool-call controls.
- [ ] Limit what the app and its tools can access.
- [ ] Add or improve monitoring (SOP-62).
- [ ] Monitor for 30 days.

## 7. Communication

App and AI teams at once; CISO, legal and privacy for data leakage.

## 8. Evidence to keep

The prompts and responses involved, the tool calls, the data leaked, and the source.

## 9. Lessons learned

Did the app treat processed content as commands? Were guardrails and tool access tight enough? Map against the OWASP LLM Top 10 and MITRE ATLAS. Detections to add: injection patterns, data-leakage responses, abnormal tool calls.
