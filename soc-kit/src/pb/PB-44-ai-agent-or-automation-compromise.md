---
id: PB-44
title: AI Agent or Automation Compromise
owner: SOC Lead
audience: SOC analyst (L2/L3), automation and AI teams
review: Every 6 months, and after every real incident that used this playbook
summary: How to respond when an AI agent or automation (a SOAR workflow, an AI triage agent, a bot) is compromised or manipulated: it holds powerful access and can act at machine speed, so a compromise can be turned against you.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-44 |
| **Default severity** | High; Critical when the agent can take or took business-affecting actions |
| **Escalate to Critical when** | The agent holds powerful access and was driven to act harmfully, or its credentials were stolen |
| **MITRE ATT&CK** | T1078 Valid Accounts, T1648 Serverless Execution, T1059 Command and Scripting Interpreter; MITRE ATLAS for AI manipulation |
| **Typical alerts** | An AI agent or automation acting outside its normal pattern, prompt injection steering an agent, the agent's credentials used elsewhere, an automation taking unexpected actions, abnormal tool calls |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

AI agents and automations (SOAR workflows, AI triage agents, bots) hold powerful access and act at machine speed. If one is compromised, through stolen credentials, or manipulated, through prompt injection that makes it follow attacker instructions, it can be turned into a fast, trusted attacker inside your environment. This is especially serious for an agent wired to tools that can act (disable accounts, isolate hosts, move data). Success for the defender: the agent is stopped and contained, what it did is scoped, and its access and input handling are fixed. See also SOP-52 and GOV-11.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| The agent or automation acting outside its normal pattern | Automation and agent logs |
| Prompt injection steering an AI agent | The agent's inputs and reasoning logs |
| The agent's credentials used from elsewhere | Identity and access logs |
| An automation taking unexpected actions | Action and audit logs |
| Abnormal tool or API calls by the agent | Tool and API logs |

## 3. Triage (first 15 to 30 minutes)

- [ ] Which agent or automation, and what access does it hold?
- [ ] What did it do that is unexpected, and did it take any business-affecting action?
- [ ] Is it compromised credentials or manipulation (prompt injection)?
- [ ] Can you switch it off quickly?

Decision: an agent acting abnormally, High; one that took or can take harmful action, Critical, and stop it now.

> DANGER: An AI agent or automation with tool access can act across your environment at machine speed. If it is compromised or manipulated, stop it immediately: disable the automation or revoke its credentials. Do not leave a possibly-hijacked agent running while you investigate.

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What did the agent do? | Its action and tool-call logs |
| Compromised or manipulated? | Stolen credentials versus injected instructions in its inputs |
| What did it reach or change? | The systems and data its actions touched |
| Who or what drove it? | The input or actor behind the behaviour |

## 5. Containment

| Action | Owner |
|:---|:---|
| Disable the automation or revoke the agent's credentials immediately | Automation team |
| Reverse the actions it took where possible | Owners |
| Rotate the agent's credentials and tokens | Owners |
| Block the source of manipulation | SOC |

## 6. Eradication and recovery

- [ ] Fix the cause: stolen credentials (rotate, protect) or manipulation (treat inputs as data, add guardrails).
- [ ] Restore the agent only with least access, human approval for actions, and logging (SOP-52).
- [ ] Review what the agent can reach and reduce it.
- [ ] Monitor the agent closely.

## 7. Communication

Automation and AI teams at once; CISO for a powerful agent or harmful actions; owners of any systems the agent affected.

## 8. Evidence to keep

The agent's action and tool-call logs, the inputs that manipulated it (if injection), the credential use, and what it reached.

## 9. Lessons learned

Did the agent have more access than it needed, and were its actions behind human approval? Did it treat inputs as commands? Detections to add: agent acting outside its pattern, abnormal tool calls, agent credential use from new sources.
