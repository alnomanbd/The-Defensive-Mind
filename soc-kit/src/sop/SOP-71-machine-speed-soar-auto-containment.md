---
id: SOP-71
title: Machine-Speed SOAR Auto-Containment
owner: SOC Lead with the automation and SOAR team
audience: SOAR engineers, L2 and L3 analysts, SOC Lead
review: Every 6 months
summary: How to let the SOC contain high-confidence, machine-speed attacks automatically, within seconds, because a human cannot react fast enough to an AI-driven attack that pivots in minutes. This covers which actions are safe to automate, the guardrails that stop automation causing its own damage, and the human-in-the-loop line.
---
## 1. Purpose

AI-driven attacks move faster than a human triage queue. By the time an analyst opens the alert, the attack may have pivoted. For a narrow set of high-confidence signals, [ORGANISATION] lets automation contain the attack within seconds, then brings a human in to confirm and widen the response. This procedure sets what may be automated, how it is kept safe, and where the human line stays.

> NOTE: Automate containment only where you are confident and the action is reversible or low-harm. The aim is to stop the clock on an obvious machine-speed attack, not to let automation make irreversible decisions on weak signals.

## 2. Scope

Automated containment actions triggered by high-confidence detections (chiefly the behavioural and velocity rules in SOP-69) on [ORGANISATION] assets. Lower-confidence alerts stay with human triage (SOP-03).

## 3. What is safe to auto-contain

| Signal (high confidence) | Automated action | Why it is safe |
|---|---|---|
| A source matching a high-confidence velocity rule (SOP-69) | Block the source at the WAF or firewall | Reversible; a wrong block is quickly undone |
| A confirmed-malicious session or token in use | Revoke that session and its tokens | Scoped to one session; forces re-auth |
| A credential used from a scanning source moments after recon | Disable the account and revoke sessions | Reversible; protects fast, confirm after |
| An endpoint showing confirmed exploit behaviour | Network-isolate the host (SOP-19) | Reversible; host stays up for forensics |
| A newly disclosed CVE being exploited on an asset | Apply the pre-staged virtual patch (WAF rule, SOP-68) | Adds a control; does not remove service |

> WARNING: Pair the block with the revoke automatically. Blocking the source without revoking the credential lets the attack return from a new address with the same access. The automation should do both in one play, the same point made in PB-47.

## 4. Guardrails so automation does not cause harm

- [ ] Allow-list critical sources and assets that must never be auto-blocked or auto-isolated (core infrastructure, key partners, your own tooling).
- [ ] Cap scope per run: an automated play acts on one source, one account or one host, not a sweep, unless a human approves.
- [ ] Rate-limit the automation itself, so a noisy or spoofed signal cannot trigger mass action.
- [ ] Make every automated action reversible in one step, and log it with the trigger that caused it.
- [ ] Fail safe: if the automation is unsure or a guardrail trips, it raises a high-priority alert instead of acting.

> WARNING: An attacker who learns your auto-containment rules can weaponise them, for example by spoofing a trusted source to get it blocked (a denial-of-service through your own automation). Keep the allow-list, the per-run cap and the rate limit so a single signal can never cause wide damage.

## 5. The human-in-the-loop line

| Decision | Who |
|---|---|
| Reversible, scoped containment on a high-confidence signal | Automation, then notify a human at once |
| Widening the response beyond the first source, account or host | Human approves |
| Any irreversible action (deletion, data destruction, a mass change) | Human only, never automated |
| Standing down or releasing a contained asset | Human confirms it is safe |

Every automated action creates a case (SOP-08) and pages the on-shift analyst, so a human reviews within minutes, confirms it was right, and takes over the full response (PB-47).

## 6. Build and test the plays

- [ ] Build each play in the SOAR platform with its trigger, its single action, its guardrails and its notification.
- [ ] Test each play in a safe mode first (simulate the action, log what it would do) before letting it act for real.
- [ ] Red-team the automation: try to trigger it falsely and confirm the guardrails hold (SOP-46).
- [ ] Review which plays act automatically versus suggest-only, and move a play to fully automatic only once it has proven accurate.

## 7. Records and metrics

- [ ] Log every automated containment with its trigger, action, scope and the human review that followed.
- [ ] Track time-to-containment for automated versus manual response (GOV-08); the automated path should be seconds, the manual path minutes.
- [ ] Review false automated actions; each one tunes the trigger or the guardrail.

## 8. Review

Reviewed every 6 months, and after any automated action that was wrong or any attack that outran the automation.
