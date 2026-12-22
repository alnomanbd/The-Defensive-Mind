---
id: SOP-51
title: AI-Assisted Triage and Human Review
owner: SOC Lead
audience: L1 and L2 analysts, SOC manager
review: Every 6 months
summary: How to use an AI assistant to speed up alert triage while keeping a human in control of every decision, so the SOC gets faster without trusting a confident, sometimes wrong, machine.
---
## 1. Purpose

Artificial intelligence (AI), especially large language models (LLMs), can summarise alerts, suggest next steps and draft queries, saving analyst time. It can also be confidently wrong and be manipulated. This procedure uses AI to speed up triage while a human stays in control of the verdict and any action.

> WARNING: AI assists triage; it does not decide it. Treat an AI summary or suggestion as a lead to verify, never a verdict to act on. The analyst remains responsible for the result. "The AI said so" is not a defence for a wrong close or a wrong action.

## 2. Scope

Use of approved AI assistants in alert triage by the SOC of [ORGANISATION]. Which tools are approved and what data they may receive is set in the AI Use policy (GOV-11).

## 3. Where AI helps in triage

| Use | How AI helps |
|---|---|
| Summarising | Condense a long alert or case into the key points |
| Enrichment | Pull together context on an IP, domain, user or host |
| Query drafting | Turn a plain-language question into a SIEM query to test and correct |
| Suggesting next steps | Propose what to check next, for the analyst to judge |
| Drafting notes | A first draft of the case note, for the analyst to verify and own |

## 4. Where the human stays in control

- [ ] The verdict (true or false positive) is the analyst's, confirmed against evidence.
- [ ] Any action (close, escalate, contain) is the analyst's decision.
- [ ] An AI-drafted conclusion is checked against the evidence before it stands.
- [ ] An AI-drafted query is tested before it is trusted.

## 5. Data rules

- [ ] Use only approved AI tools, with only the data they are approved for (GOV-11).
- [ ] Never paste secrets, credentials, or another person's private data into an AI tool.
- [ ] Do not upload confidential files to a public AI service.

## 6. Procedure

1. Use the approved assistant to summarise and enrich the alert.
2. Read the AI output as input, not answer; check it against the actual evidence.
3. Make the verdict and severity yourself.
4. If AI drafted the note, verify every claim in it before saving; you own it.
5. For any action, decide and act yourself (or get approval per GOV-04).

## 7. Watch for AI failures

- [ ] Hallucination: AI stating something confidently that the evidence does not support.
- [ ] Prompt injection: attacker text in an alert or log trying to steer the AI; do not let AI act on instructions found in data.
- [ ] Over-reliance: closing cases on the AI summary without looking at the evidence.

## 8. Measure it

- [ ] Track whether AI-assisted triage is faster and still accurate.
- [ ] Track any wrong closes where the analyst over-trusted AI; feed back into training.
- [ ] If the assistant is unreliable for a class of alert, stop using it there.

## 9. Review

Reviewed every 6 months (AI changes fast).
