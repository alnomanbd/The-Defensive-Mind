---
id: SOP-56
title: Cloud Detection and Response and CNAPP Alerts
owner: SOC Lead
audience: L2 and L3 analysts, cloud team
review: Every 12 months
summary: How to handle cloud detection and response (CDR) and cloud-native application protection platform (CNAPP) alerts: runtime threats, posture findings, and the link between a misconfiguration and an active attack.
---
## 1. Purpose

Cloud security spans two things: posture (is it configured safely?) and runtime (is something attacking it now?). CDR watches runtime; CNAPP joins posture, workload and identity findings. This procedure handles both kinds of alert and connects a weakness to an active threat.

> NOTE: A posture finding (an open bucket, a wide permission) is a weakness; a runtime detection is an attack in progress. The two connect: attackers exploit the weaknesses CNAPP flags. Treat a runtime alert on a system that also has a serious posture finding as higher priority.

## 2. Scope

CDR and CNAPP alerts for [ORGANISATION] across cloud providers and container platforms.

## 3. Two kinds of finding

| Kind | Example | Urgency |
|---|---|---|
| Posture (misconfiguration) | Public bucket, over-wide IAM, no logging, unpatched image | Fix on a risk-based schedule |
| Runtime (active threat) | Credential exfiltration, crypto mining, container breakout, anomalous API calls | Investigate now |

## 4. Handling a runtime (CDR) alert

1. Triage as a cloud alert (SOP-29): which account, identity, region, and what it did.
2. Scope across all regions and identities; look for persistence and logging tampering.
3. Respond per the cloud account compromise playbook: deactivate the credential, revoke sessions, remove attacker-created identities, restore logging.

## 5. Handling a posture (CNAPP) finding

1. Assess the risk: what is exposed, and is it internet-facing or near crown jewels?
2. Check whether it is already being exploited (link posture to runtime and logs).
3. Raise it to the owner to fix, prioritised by risk; track to closure.
4. For a critical, exploitable, exposed finding, treat it like a critical vulnerability (SOP-30).

## 6. Connecting posture and runtime

- [ ] When a runtime attack hits a resource, check its posture: the weakness they used is often already flagged.
- [ ] When a serious posture finding exists on an exposed resource, watch it closely for exploitation.
- [ ] Feed exploited weaknesses back as priorities for the cloud team.

## 7. Containers and workloads

CNAPP also covers container and Kubernetes workloads: vulnerable images, risky configurations, and runtime threats (container breakout, suspicious process in a pod). Handle a runtime container threat as an active attack; handle image and configuration findings as posture.

## 8. Records

Record runtime alerts with the full cloud scope, and posture findings with their risk and closure.

## 9. Review

Reviewed every 12 months.
