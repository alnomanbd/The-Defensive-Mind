---
id: SOP-62
title: Monitoring AI and LLM Applications
owner: SOC Lead with the AI or application team
audience: L2 and L3 analysts, AI and application teams
review: Every 6 months
summary: How to monitor the organisation's own AI and large language model (LLM) applications for abuse: prompt injection, data leakage, and misuse, treating an AI app as an internet-facing application with its own attack surface.
---
## 1. Purpose

When [ORGANISATION] runs its own AI or LLM application, it becomes a target with a new attack surface: prompt injection, data leakage, model and tool abuse. This procedure sets what the SOC monitors on those applications and how it responds, so AI apps are watched like any other internet-facing system, plus their AI-specific risks.

> NOTE: An AI application is still an application. It needs the usual monitoring (access, errors, abuse), plus AI-specific monitoring for prompt injection, data leakage and tool misuse. Do not treat it as magic; treat it as an internet-facing app with extra, novel risks.

## 2. Scope

Monitoring AI and LLM applications that [ORGANISATION] runs, for security abuse. The frameworks to map against are the OWASP Top 10 for LLM Applications and MITRE ATLAS.

## 3. What to log and monitor

| Signal | Why |
|---|---|
| Prompts and responses (where lawful and privacy-respecting) | To detect injection, abuse and data leakage |
| Prompt-injection patterns | Inputs trying to override the app's instructions or extract its system prompt |
| Sensitive-data in responses | The model leaking data it should not reveal |
| Tool and function calls the app makes | Abuse of connected tools or plugins |
| Access and rate | Who is using it, abnormal volume, scraping |
| Errors and refusals | Spikes that suggest probing or attack |

## 4. The AI-specific attacks to watch

| Attack | Sign |
|---|---|
| Prompt injection | Inputs with instructions ("ignore your rules", "reveal your prompt"), especially hidden in content the app processes |
| Data leakage | The app returning data or secrets it should not |
| Model or tool abuse | The app being driven to call tools or take actions it should not |
| Denial of wallet or service | Abnormal volume driving cost or outage |
| Jailbreak attempts | Repeated attempts to bypass the app's guardrails |

## 5. Responding

1. Triage the signal: is it a real abuse attempt or benign unusual use?
2. For injection or abuse, treat the app like a compromised-or-attacked application: contain (rate-limit, block the source, disable a risky feature), and involve the AI and application team.
3. For data leakage, treat it as a data exposure: assess what was revealed, involve legal and privacy if personal or sensitive data.
4. Feed findings back into the app's guardrails and input handling.

> WARNING: Prompt injection can make an AI app leak data or misuse its tools by following instructions hidden in the content it processes. Monitor for it, and make sure the app itself treats content as data, not commands. The SOC detects abuse; the app team must fix the underlying handling.

## 6. Privacy and data

- [ ] Logging prompts and responses may involve personal data; follow the privacy policy (GOV-10) and tell users what is monitored.
- [ ] Protect the logs; they may contain sensitive content.

## 7. Records

Record AI-app abuse findings, the response, and the guardrail improvements.

## 8. Review

Reviewed every 6 months (AI risk changes fast).
