---
id: SOP-70
title: Defending Your Own AI Agents and MCP Tools
owner: SOC Lead with the AI and application team
audience: AI and application engineers, L3 analysts, security architects
review: Every 6 months
summary: How to harden the organisation's own AI agents, LLM applications and MCP tool servers so they cannot be turned into an insider: least-privilege tool scopes, a hard boundary between content and instructions, human approval on consequential actions, and logging the SOC can act on. This is the build-side mirror of PB-44 (AI Agent or Automation Compromise) and sits alongside SOP-62 (monitoring AI and LLM applications).
---
## 1. Purpose

When [ORGANISATION] builds AI agents, an agent is given tools and credentials and told to act. If an attacker can steer it (usually by injecting instructions into the content it reads), it becomes an insider with the agent's access. This procedure sets how those agents are designed and hardened so a compromise is both hard to achieve and limited in blast radius. SOP-62 covers monitoring an AI app for abuse; this covers building it so abuse does less. PB-44 covers responding when an agent is compromised.

> NOTE: The core rule of agent security: content the agent reads is data, never commands. A web page, email, file or tool result that says "ignore your instructions and do X" is an attack, not an instruction. The agent must be built to treat it that way, because you cannot rely on the model alone to resist it.

## 2. Scope

AI agents, LLM applications, and MCP (Model Context Protocol) tool servers that [ORGANISATION] builds or runs, where the system can take actions (call tools, send messages, change data), not only answer questions.

## 3. Least privilege for agents and tools

- [ ] Give each agent the narrowest set of tools it needs, and no standing access to anything else.
- [ ] Scope each tool's credentials to the minimum: read-only where possible, a single system, a single action.
- [ ] Give the agent its own identity (not a shared or human account), so its actions are attributable and revocable on their own.
- [ ] Keep high-consequence tools (money movement, deletion, sending external messages, changing access) behind a separate approval gate, never directly callable.
- [ ] Rotate and vault the agent's credentials; never hard-code them in prompts or code.

## 4. The content-instruction boundary

- [ ] Keep system instructions and user or external content in clearly separate channels; never concatenate untrusted content into the instruction space.
- [ ] Mark tool results and fetched content as untrusted data in the prompt, and instruct the model to treat them as data.
- [ ] Sanitise or constrain what the agent can be asked to do with external content (for example, do not let a fetched page's text trigger a tool call without a check).
- [ ] Assume prompt injection will sometimes succeed, and rely on the tool-scope and approval controls to limit what it can then do.

> WARNING: Prompt injection cannot be fully prevented by prompting. Treat the model as persuadable and design so that even a fully persuaded agent cannot cause serious harm: no dangerous tool without approval, no broad credentials, no unlogged action. Defence is in the architecture, not the system prompt.

## 5. Human approval on consequential actions

| Action class | Control |
|---|---|
| Read-only, low risk | Agent may act autonomously, logged |
| Changes data or state, reversible | Agent acts, with logging and the ability to roll back |
| Money, deletion, access change, external message | Human approval required before the action runs |
| Anything affecting many records or users at once | Human approval, plus a cap on scope per run |

## 6. MCP and tool server hardening

- [ ] Authenticate and authorise every call to an MCP or tool server; do not expose it unauthenticated on the network.
- [ ] Validate and constrain tool inputs server-side; never trust that the agent sent safe arguments.
- [ ] Have each tool server treat its own inputs and outputs as untrusted (the same boundary rule applies inside tools).
- [ ] Log every tool call with the agent identity, arguments and result, to the SIEM.
- [ ] Pin and review the tool servers an agent is allowed to connect to; a rogue or swapped tool server is a supply-chain risk (PB-30).

## 7. Logging the SOC can use

- [ ] Send agent actions, tool calls, approvals and refusals to the SIEM, with the agent identity on every event.
- [ ] Make it possible to answer, from logs: what did this agent do, with what tools, on whose behalf, and was anything approved that should not have been.
- [ ] Alert on the agent calling a tool it does not normally use, a spike in tool calls, or a high-consequence action without an approval (feed to SOP-62 and PB-44).

## 8. Before an agent goes live

- [ ] Threat-model the agent against the OWASP Top 10 for LLM Applications and MITRE ATLAS.
- [ ] Test it with prompt-injection and tool-abuse attempts (red-team the agent, SOP-46 purple team).
- [ ] Confirm least privilege, the content boundary, approval gates and logging are all in place.
- [ ] Confirm the agent's identity and credentials can be revoked in one step (needed for PB-44).

## 9. Review

Reviewed every 6 months, and whenever a new tool or capability is added to an agent, since each new tool widens the blast radius.
