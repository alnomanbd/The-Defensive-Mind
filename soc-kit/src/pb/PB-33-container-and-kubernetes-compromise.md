---
id: PB-33
title: Container and Kubernetes Compromise
owner: SOC Lead
audience: SOC analyst (L2/L3), platform and cloud teams
review: Every 12 months, and after every real incident that used this playbook
summary: How to respond when a container or Kubernetes cluster is compromised: a malicious or exploited container, a container breakout, abuse of the Kubernetes API, or a cryptominer in a pod.
---
## Playbook card

| Field | Value |
|:---|:---|
| **ID** | PB-33 |
| **Default severity** | High; Critical for a cluster-wide compromise or breakout to the node |
| **Escalate to Critical when** | The Kubernetes control plane, a node, or many workloads are compromised |
| **MITRE ATT&CK** | T1610 Deploy Container, T1611 Escape to Host, T1613 Container and Resource Discovery, T1552.007 Container API, T1496 Resource Hijacking |
| **Typical alerts** | A suspicious process in a pod, a container running as privileged or mounting the host, unexpected `kubectl` or Kubernetes API calls, a new or unknown image, cryptomining in a pod |
| **Owner** | SOC Lead |
| **Last reviewed** | 2026-12-23 |

## 1. Summary

Containers and Kubernetes add their own attack surface: a vulnerable or malicious container, a breakout from a container to the host node, abuse of the Kubernetes API, over-privileged pods, and exposed dashboards or kubelets. A compromise can stay in one pod or spread to the node and the cluster. Success for the defender: the compromised workload is contained, whether it broke out or spread is established, and the cluster's configuration weakness is fixed.

## 2. Triggers and detection

| Signal | Log source |
|:---|:---|
| A suspicious process in a container | Runtime security (Falco), EDR |
| A privileged container or one mounting the host filesystem | Admission control, config |
| Unexpected Kubernetes API or `kubectl` activity | API server audit logs |
| A new or unknown image deployed | Registry and admission logs |
| Cryptomining or anomalous resource use in a pod | Runtime metrics, CDR |

## 3. Triage (first 15 to 30 minutes)

- [ ] Which pod, workload, namespace and cluster?
- [ ] Is the container privileged or mounting the host (breakout risk)?
- [ ] Did activity reach the node or the Kubernetes API?
- [ ] How did it start: a vulnerable image, an exploit, a stolen credential, an exposed API?

Decision: single pod, High; breakout to the node or control-plane abuse, Critical, open the war room (SOP-42).

## 4. Investigation

| Question | Where to look |
|:---|:---|
| What is running in the container? | Runtime security, process and network activity |
| Did it break out to the node? | Node processes, host mounts, privileged access |
| Did it reach the Kubernetes API? | API server audit logs; new resources, roles, secrets |
| Scope across the cluster | Other pods, the same image, service accounts used |

## 5. Containment

| Action | Owner |
|:---|:---|
| Isolate or delete the compromised pod (after capturing evidence) | Platform team |
| Cordon the affected node if breakout is suspected | Platform team |
| Revoke the service account and any Kubernetes secrets the attacker reached | Platform team |
| Block the attacker's infrastructure and bad images | SOC |

## 6. Eradication and recovery

- [ ] Redeploy from a clean, scanned image; remove the vulnerable or malicious one.
- [ ] Rotate secrets and service-account tokens the attacker could reach.
- [ ] Fix the weakness: no privileged pods, admission control, network policies, secured API and kubelet.
- [ ] Rebuild a compromised node.
- [ ] Monitor the cluster closely.

## 7. Communication

Platform and cloud teams; CISO and the war room for a cluster-wide or control-plane compromise.

## 8. Evidence to keep

Runtime security events, API server audit logs, the pod and image details, and the node activity if a breakout.

## 9. Lessons learned

Why could the container do what it did (privileged, host mount, exposed API)? Are images scanned and admission control in place? Detections to add: suspicious pod processes, privileged containers, anomalous Kubernetes API use, cryptomining in pods.
