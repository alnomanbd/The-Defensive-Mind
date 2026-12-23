# SOC Document Kit: Catalogue

Editable Word (.docx) documents that a SOC needs to run, written for any organisation. Every document uses `[ORGANISATION]` and other bracketed placeholders, so it can be adapted in minutes.

Source files live in `soc-kit/src/`. `python soc-kit/build.py` turns them into Word files under `docs/downloads/soc-kit/`, which the website serves.

Status: **Done** = published, **Next** = in the current batch, blank = planned.

## GOV: Governance (the rules of the SOC)

| ID | Document | Status |
|---|---|---|
| GOV-01 | SOC Charter | Done |
| GOV-02 | Operating Model and Service Catalogue | Done |
| GOV-03 | Severity, Priority and SLA Standard | Done |
| GOV-04 | Escalation and Contact Matrix | Done |
| GOV-05 | SOC RACI | Done |
| GOV-06 | Incident Response Policy | Done |
| GOV-07 | Log Management and Retention Policy | Done |
| GOV-08 | SOC Metrics and KPI Standard | Done |
| GOV-09 | SOC Roadmap and Maturity Plan | Done |
| GOV-10 | Privacy and Data Handling in Investigations | Done |
| GOV-11 | AI Use in the SOC Policy (approved tools, data rules, human review) | Done |

## SOP: Standard Operating Procedures (how routine work is done)

| ID | Document | Area | Status |
|---|---|---|---|
| SOP-01 | Shift Start and Platform Health Check | Daily operations | Done |
| SOP-02 | Alert Queue Monitoring | Daily operations | Done |
| SOP-03 | Alert Triage and Classification (TP, FP, BTP) | Daily operations | Done |
| SOP-04 | Alert Enrichment (IP, domain, hash, user, host) | Daily operations | Done |
| SOP-05 | Severity Assignment and Escalation | Daily operations | Done |
| SOP-06 | Shift Handover | Daily operations | Done |
| SOP-07 | On-Call and After-Hours Response | Daily operations | Done |
| SOP-08 | Case Management (open, merge, close) | Daily operations | Done |
| SOP-09 | Daily, Weekly and Monthly Reporting | Daily operations | Done |
| SOP-10 | False Positive Handling and Tuning Requests | Daily operations | Done |
| SOP-11 | Log Source Onboarding | Detection and platform | Done |
| SOP-12 | Log Source Health and Silent Source Response | Detection and platform | Done |
| SOP-13 | Detection Rule Lifecycle | Detection and platform | Done |
| SOP-14 | Detection Testing with Atomic Red Team, MITRE Caldera and Infection Monkey | Detection and platform | Done |
| SOP-15 | SIEM Platform Maintenance (patching, retention, backup) | Detection and platform | Done |
| SOP-16 | SOC Tool Access and Account Review | Detection and platform | Done |
| SOP-17 | SOC Change Management | Detection and platform | Done |
| SOP-18 | EDR and XDR Alert Handling | Endpoint | Done |
| SOP-19 | Host Isolation and Release | Endpoint | Done |
| SOP-20 | Endpoint Agent Deployment and Health | Endpoint | Done |
| SOP-21 | UEBA Anomaly Review | Endpoint | Done |
| SOP-22 | Device Control and USB Exceptions | Endpoint | Done |
| SOP-23 | Reported Phishing Mailbox Handling | Email and identity | Done |
| SOP-24 | Email Search and Purge | Email and identity | Done |
| SOP-25 | Account Disable and Session Revocation | Email and identity | Done |
| SOP-26 | Privileged Access Monitoring | Email and identity | Done |
| SOP-27 | Firewall, WAF and Proxy Block Requests | Network and cloud | Done |
| SOP-28 | Network IDS Alert Handling (Suricata, Zeek) | Network and cloud | Done |
| SOP-29 | Cloud Security Alert Handling | Network and cloud | Done |
| SOP-30 | Critical Vulnerability and Zero-Day Response | Network and cloud | Done |
| SOP-31 | Threat Intelligence Feed Management | Threat intelligence | Done |
| SOP-32 | IOC Lifecycle (add, sweep, expire) | Threat intelligence | Done |
| SOP-33 | Threat Advisory and Flash Reports | Threat intelligence | Done |
| SOP-34 | Dark Web and Brand Monitoring | Threat intelligence | Done |
| SOP-35 | Threat Hunt Execution | Threat hunting | Done |
| SOP-36 | Evidence Collection and Chain of Custody | DFIR | Done |
| SOP-37 | Live Response and Triage Collection | DFIR | Done |
| SOP-38 | Memory Acquisition | DFIR | Done |
| SOP-39 | Disk Imaging | DFIR | Done |
| SOP-40 | Malware Sample Handling and Sandbox Analysis | DFIR | Done |
| SOP-41 | Log Preservation and Legal Hold | DFIR | Done |
| SOP-65 | DFIR Toolkit and Forensic Distributions | DFIR | Done |
| SOP-66 | Windows Host Compromise Investigation | DFIR | Done |
| SOP-67 | Linux Host Compromise Investigation | DFIR | Done |
| SOP-42 | Major Incident and War Room | Incident management | Done |
| SOP-43 | Incident Communication and Stakeholder Updates | Incident management | Done |
| SOP-44 | Post-Incident Review | Incident management | Done |
| SOP-45 | Tabletop Exercise | Incident management | Done |
| SOP-46 | Purple Team Exercise | Incident management | Done |
| SOP-47 | Analyst Onboarding | People and knowledge | Done |
| SOP-48 | Knowledge Base Maintenance | People and knowledge | Done |
| SOP-49 | SOC Business Continuity (SIEM or tooling down) | People and knowledge | Done |
| SOP-50 | Quality Assurance and Case Review | People and knowledge | Done |
| SOP-51 | AI-Assisted Triage and Human Review | Modern and AI SOC | Done |
| SOP-52 | Building and Running an AI Triage Agent (LLM, SOAR, MCP tools) | Modern and AI SOC | Done |
| SOP-53 | Detection as Code Pipeline (Git, CI tests, deployment) | Modern and AI SOC | Done |
| SOP-54 | Risk-Based Alerting | Modern and AI SOC | Done |
| SOP-55 | Identity Threat Detection and Response (ITDR) | Modern and AI SOC | Done |
| SOP-56 | Cloud Detection and Response (CDR) and CNAPP Alerts | Modern and AI SOC | Done |
| SOP-57 | SaaS Security Monitoring (SSPM, OAuth apps) | Modern and AI SOC | Done |
| SOP-58 | Deception, Honeytokens and Canaries | Modern and AI SOC | Done |
| SOP-59 | Breach and Attack Simulation (BAS) Programme | Modern and AI SOC | Done |
| SOP-60 | Continuous Threat Exposure Management (CTEM) | Modern and AI SOC | Done |
| SOP-61 | Security Data Pipeline and Log Cost Management (OCSF, data lake) | Modern and AI SOC | Done |
| SOP-62 | Monitoring AI and LLM Applications | Modern and AI SOC | Done |
| SOP-63 | OT and IoT Security Monitoring | Modern and AI SOC | Done |
| SOP-64 | Working with an MDR or Co-Managed SOC Provider | Modern and AI SOC | Done |
| SOP-68 | Rapid Exposure and Emergency Patch Management | Modern and AI SOC | Done |
| SOP-69 | Behavioural and Velocity-Based Detection for Automated Attacks | Modern and AI SOC | Done |
| SOP-70 | Defending Your Own AI Agents and MCP Tools | Modern and AI SOC | Done |
| SOP-71 | Machine-Speed SOAR Auto-Containment | Modern and AI SOC | Done |

## PB: Incident Response Playbooks (what to do when a specific attack happens)

| ID | Playbook | Status |
|---|---|---|
| PB-01 | Phishing | Done |
| PB-02 | Business Email Compromise (BEC) | Done |
| PB-03 | Account Compromise | Done |
| PB-04 | Brute Force and Password Spraying | Done |
| PB-05 | Credential Leak and Dark Web Exposure | Done |
| PB-06 | MFA Fatigue and MFA Bypass | Done |
| PB-07 | Impossible Travel and Suspicious Sign-in | Done |
| PB-08 | Malware and Infostealer | Done |
| PB-09 | Ransomware | Done |
| PB-10 | Web Shell | Done |
| PB-11 | Web Application Attack (SQL injection, XSS, path traversal) | Done |
| PB-12 | Vulnerability Exploitation and Zero-Day | Done |
| PB-13 | Data Exfiltration | Done |
| PB-14 | Insider Threat | Done |
| PB-15 | DDoS | Done |
| PB-16 | Cloud Account Compromise | Done |
| PB-17 | Cloud Storage Exposure | Done |
| PB-18 | Cryptomining and Cryptojacking | Done |
| PB-19 | Lateral Movement | Done |
| PB-20 | Privilege Escalation | Done |
| PB-21 | Credential Dumping | Done |
| PB-22 | Command and Control (C2) Beaconing | Done |
| PB-23 | DNS Tunnelling | Done |
| PB-24 | Living off the Land and Suspicious Scripts | Done |
| PB-25 | Log Clearing and Defence Evasion | Done |
| PB-26 | Rogue Admin and Unauthorised Account | Done |
| PB-27 | Unauthorised Scanning and Reconnaissance | Done |
| PB-28 | Lost or Stolen Device | Done |
| PB-29 | USB and Removable Media | Done |
| PB-30 | Supply Chain Compromise | Done |
| PB-31 | Secrets Leaked in Code Repositories | Done |
| PB-32 | API Abuse | Done |
| PB-33 | Container and Kubernetes Compromise | Done |
| PB-34 | AI and LLM Abuse (prompt injection, data leakage) | Done |
| PB-35 | SIM Swap | Done |
| PB-36 | Wiper and Destructive Attack | Done |
| PB-37 | Rootkit and Bootkit | Done |
| PB-38 | Rogue Wi-Fi and Network Device | Done |
| PB-39 | Third-Party and Vendor Breach | Done |
| PB-40 | Website Defacement | Done |
| PB-41 | Deepfake Voice or Video Fraud | Done |
| PB-42 | OAuth Consent Phishing and Token Theft | Done |
| PB-43 | SaaS Application Compromise | Done |
| PB-44 | AI Agent or Automation Compromise | Done |
| PB-45 | Honeytoken or Canary Triggered | Done |
| PB-46 | Session Hijacking and Adversary-in-the-Middle Phishing | Done |
| PB-47 | Autonomous and Agentic Attack Detected | Done |

## TPL: Forms, Reports and Records (what the SOC fills in)

| ID | Document | Used | Status |
|---|---|---|---|
| TPL-01 | Daily Shift Report | Every shift | Done |
| TPL-02 | Shift Handover | Every shift change | Done |
| TPL-03 | Weekly SOC Report | Weekly | Done |
| TPL-04 | Monthly SOC Report | Monthly | Done |
| TPL-05 | Quarterly Executive Report | Quarterly | Done |
| TPL-06 | Annual SOC Report | Yearly | Done |
| TPL-07 | Incident Report: Initial Notification | Per incident | Done |
| TPL-08 | Incident Report: Final | Per incident | Done |
| TPL-09 | Incident Timeline and Decision Log | Per incident | Done |
| TPL-10 | Post-Incident Review | Per incident | Done |
| TPL-11 | Situation Report (sitrep) for Stakeholders | During major incidents | Done |
| TPL-12 | Evidence Chain of Custody Form | Per evidence item | Done |
| TPL-13 | Forensic Acquisition Record | Per acquisition | Done |
| TPL-14 | Malware Analysis Report | Per sample | Done |
| TPL-15 | Threat Hunt Record | Per hunt | Done |
| TPL-16 | Hunt Hypothesis Request | As needed | Done |
| TPL-17 | Threat Intelligence Flash Advisory | As needed | Done |
| TPL-18 | Threat Landscape Report | Quarterly | Done |
| TPL-19 | IOC Submission | As needed | Done |
| TPL-20 | Vulnerability Advisory | As needed | Done |
| TPL-21 | Detection Rule Request | As needed | Done |
| TPL-22 | Detection Rule Documentation | Per rule | Done |
| TPL-23 | Tuning and Exception Request | As needed | Done |
| TPL-24 | Risk Acceptance | As needed | Done |
| TPL-25 | Change Request | Per change | Done |
| TPL-26 | Log Source Onboarding Request | Per source | Done |
| TPL-27 | SOC Tool Access Request | Per request | Done |
| TPL-28 | On-Call Log | Per on-call week | Done |
| TPL-29 | Tabletop Exercise Pack | Per exercise | Done |
| TPL-30 | Purple Team Test Report | Per exercise | Done |
| TPL-31 | DFIR Investigation Report | Per investigation | Done |
| TPL-32 | Agentic Offensive Framework Threat Profile | Reference, quarterly | Done |

## SOC Training (separate module)

SOC Training is its own part of the website, apart from the handbook and this kit. Each training module has short lessons, hands-on labs, a self-check quiz and links to the matching SOPs and playbooks. It lives in `docs/training/`.

| Module | Covers |
|---|---|
| T01 SOC Foundations | What a SOC does, tiers, alert lifecycle, TP/FP/BTP, severity, the daily rhythm, reports |
| T02 SIEM Platforms | Splunk (SPL), Microsoft Sentinel (KQL), Elastic and OpenSearch, IBM QRadar (AQL), Wazuh: architecture, search basics, the same 20 questions in every query language |
| T03 Log Sources Every Analyst Must Know | Windows event IDs, Sysmon, Linux auth and auditd, web server, firewall, proxy, DNS, email, identity provider, cloud audit logs |
| T04 Endpoint Security | EPP and NGAV, EDR, XDR, MDR, UEBA, NDR, DLP, HIPS, application allow-listing, device control, FIM, Sysmon, osquery (fleet queries, packs, FleetDM), Wazuh agent, Velociraptor, MDM and UEM, CIS hardening |
| T05 Network Security Monitoring | Zeek, Suricata, NetFlow, PCAP basics, DNS and proxy analysis |
| T06 Email, Identity and Cloud Security | Mail flow and headers, Entra ID and Okta logs, AWS, Azure and Google Cloud audit logs |
| T07 Threat Intelligence | CTI lifecycle, intelligence requirements, Kill Chain, Diamond Model, MITRE ATT&CK, Pyramid of Pain, STIX and TAXII, MISP and OpenCTI, writing intel reports |
| T08 Threat Hunting | Live hunting with osquery and Velociraptor, YARA sweeps, hunting models (hypothesis, intel, analytics driven), PEAK and TaHiTI, data you need, hunt library by ATT&CK tactic, from hunt to detection |
| T09 Detection Engineering | Detection as code, Sigma rule writing and conversion (sigma-cli, pySigma backends), YARA rule writing and testing, testing with Atomic Red Team, MITRE Caldera and Infection Monkey, tuning, ATT&CK coverage |
| T10 Incident Response | IR lifecycle in depth, containment decisions, communication, major incidents, tabletop practice |
| T11 DFIR | Windows, Linux, memory, network, cloud and email forensics, timelines, KAPE, Velociraptor, Volatility, Plaso, chain of custody |
| T12 Malware Analysis Basics | Safe lab, static and dynamic triage, sandboxes, YARA rules from samples, YARA sweeps with Velociraptor and osquery |
| T13 SOAR and Automation | What to automate, enrichment, case creation, approvals, n8n and Shuffle examples |
| T14 SOC Management | KPIs, staffing and shifts, reporting to management, maturity, budget |
| T16 Modern SOC Architecture | XDR, cloud-native SIEM, security data lakes and pipelines (OCSF, Amazon Security Lake, Cribl), detection as code, risk-based alerting, ITDR, CDR and CNAPP, SaaS security, deception, BAS, CTEM, zero trust telemetry, OT and IoT, MDR and co-managed models |
| T17 AI-Driven SOC | Where AI helps and where it fails, LLM copilots, AI triage agents, natural language to query, ML anomaly detection, agentic workflows with human approval, building an AI triage agent with n8n, an LLM and MCP tools, measuring AI accuracy, guardrails and data privacy |
| T18 Securing AI Systems | Threats to AI (prompt injection, data poisoning, model theft), OWASP Top 10 for LLM Applications, MITRE ATLAS, logging and monitoring LLM apps, AI-powered attacks (deepfakes, AI phishing) and how to detect them |
| T15 Career and Interviews | L1 to L3 skill paths, certifications, interview question bank with model answers |
