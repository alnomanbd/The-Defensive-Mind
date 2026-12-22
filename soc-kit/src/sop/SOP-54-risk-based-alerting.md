---
id: SOP-54
title: Risk-Based Alerting
owner: Detection Engineer (L3)
audience: Detection engineers, SOC lead
review: Every 12 months
summary: How to cut alert noise by scoring risk across many weak signals and alerting only when the combined risk is high, instead of paging on every single low-value detection.
---
## 1. Purpose

Many weak signals each raising their own alert drowns the SOC. Risk-based alerting (RBA) scores risk across signals for an entity (a user or host) and raises one alert only when the combined risk crosses a threshold. This procedure sets up RBA to cut noise while catching the attacks that show up as a pattern of small signals.

> NOTE: Risk-based alerting trades many noisy alerts for fewer, richer ones. A single "failed login" or "new admin tool" may not be worth paging on, but the same user showing several such signals in a short window is. RBA finds the pattern that individual rules miss.

## 2. Scope

Setting up and running risk-based alerting for the SOC of [ORGANISATION].

## 3. How it works

1. Detections contribute a **risk score** to an entity (user, host) instead of each raising an alert.
2. Scores accumulate over a time window.
3. When an entity's total risk crosses a threshold, one alert is raised, with all the contributing signals attached.
4. The analyst sees the whole story, not scattered low alerts.

## 4. Setting it up

- [ ] Choose the entities to score (commonly user and host).
- [ ] Convert suitable detections into risk contributors, each with a weight for how much it matters.
- [ ] Map contributors to ATT&CK so a spread across tactics raises more concern than many hits on one.
- [ ] Set the time window and the threshold for raising an alert.
- [ ] Tune weights and threshold against real data in log-only mode before going live.

## 5. Scoring well

| Principle | Why |
|---|---|
| Weight by severity and confidence | A credential-theft signal should count more than a port scan |
| Reward breadth across ATT&CK | An entity hitting several tactics is likelier a real attack than one noisy rule firing repeatedly |
| Decay old risk | Risk from last week should not keep an entity alerting today |
| Keep contributors visible | The alert must show which signals made up the score, so the analyst can investigate |

## 6. Handling an RBA alert

1. Open the alert and read the contributing signals and the timeline.
2. Investigate the entity as a whole: what is the pattern?
3. Decide the verdict from the combined picture, not one signal.
4. Tune weights if benign patterns are crossing the threshold, or real ones are not.

## 7. Benefits and cautions

- [ ] Benefit: fewer, richer alerts; patterns that single rules miss get caught.
- [ ] Caution: a wrong threshold either floods or silences; tune against real data.
- [ ] Caution: do not lose a genuinely high-severity single signal in the scoring; keep critical detections able to alert on their own.

## 8. Review

Reviewed every 12 months.
