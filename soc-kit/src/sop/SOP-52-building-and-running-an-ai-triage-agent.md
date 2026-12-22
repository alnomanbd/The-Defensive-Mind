---
id: SOP-52
title: Building and Running an AI Triage Agent
owner: Detection Engineer / Automation Engineer (L3)
audience: Automation and detection engineers, SOC manager
review: Every 6 months
summary: How to build and run an AI triage agent (an LLM joined to automation and tools) safely: it gathers and recommends, a human approves any action, and everything it does is logged and measured.
---
## 1. Purpose

An AI triage agent joins a large language model (LLM) to automation (SOAR) and tools (through connectors such as MCP) to do first-pass triage: gather context, summarise, and recommend. This procedure builds and runs one so it speeds the SOC up without acting unchecked or leaking data.

> WARNING: An AI agent wired to tools can read widely and, if allowed, act widely. If it is tricked (prompt injection) or wrong, it can act at machine speed on the wrong thing. Keep every business-affecting action behind human approval, limit what the agent can reach, and log everything it does.

## 2. Scope

Building and operating AI triage agents for the SOC of [ORGANISATION], within the AI Use policy (GOV-11) and the SOAR principles (automate enrichment, keep action human).

## 3. Design principles

- [ ] The agent gathers, summarises and recommends. It does not take business-affecting action on its own.
- [ ] Any action the agent proposes goes to a human for approval (automate-with-approval).
- [ ] The agent has the least access it needs; it cannot reach more than its job requires.
- [ ] Everything the agent reads and does is logged and reversible.
- [ ] Data rules follow GOV-11: approved model, approved data, no secrets.

## 4. What an agent is made of

| Part | Role |
|---|---|
| LLM | Reads context, summarises, reasons, drafts |
| Orchestration (SOAR or workflow tool) | Runs the steps, calls tools, enforces approval gates |
| Tool connectors (for example MCP) | Let the agent query the SIEM, enrichment and context, read-only where possible |
| Guardrails | Limits on what it can access and do, and checks on its output |
| Logging | A record of every input, tool call and output |

## 5. Building it safely

- [ ] Start with read-only tools: let the agent gather and summarise, nothing more.
- [ ] Add a human approval step before any action the agent recommends.
- [ ] Scope the agent's access tightly; give it no credentials it does not need, and protect the ones it has (it is a high-value target, SOP-16).
- [ ] Defend against prompt injection: the agent must not act on instructions found inside alerts, logs or pages; those are data.
- [ ] Log every prompt, tool call and output for review.

## 6. Running it

1. The agent triages an alert: gathers context, summarises, recommends a verdict and next step.
2. A human reviews the recommendation against the evidence.
3. The human makes the verdict and approves or rejects any action.
4. The agent's actions (and the human's) are logged.

## 7. Measuring and governing

- [ ] Measure the agent's accuracy: how often its recommendation matches the human verdict.
- [ ] Track errors, hallucinations and any injection attempts.
- [ ] If accuracy drops or it behaves oddly, turn it off and fix it.
- [ ] Review the agent's access and scope regularly, like any powerful SOC tool.

> WARNING: The agent's credentials and access are among the most powerful in the SOC. Protect them as a crown jewel, monitor the agent itself, and be able to switch it off fast. An attacker who reaches the agent could turn it against you.

## 8. Review

Reviewed every 6 months.
