# SOC Document Kit

Editable Word documents that a Security Operations Center (SOC) needs to run day to day: governance documents, standard operating procedures (SOPs), incident response playbooks, and the forms and reports the team fills in.

!!! abstract "At a glance"
    - Audience: SOC analysts, shift leads, SOC managers, anyone building a SOC
    - Format: Microsoft Word (.docx), free to adapt under CC BY 4.0
    - Outcome: a ready document set you can brand and approve for your own organisation in days, not months

## How to use the kit

- [ ] Download the document and replace every `[PLACEHOLDER]` in square brackets, starting with `[ORGANISATION]`.
- [ ] Change tool names to the ones you run. Each document names the capability first and the tool as an example.
- [ ] Right-click the table of contents and choose Update Field.
- [ ] Get the document approved, fill in the version history, and set a review date.

The full list of planned documents is in the [catalogue](https://github.com/alnomanbd/The-Defensive-Mind/blob/main/soc-kit/CATALOGUE.md). New documents are added in batches.

## Governance

| ID | Document | Download |
|---|---|---|
| GOV-01 | SOC Charter | [Word (.docx)](../downloads/soc-kit/gov/GOV-01-soc-charter.docx) |
| GOV-02 | Operating Model and Service Catalogue | [Word (.docx)](../downloads/soc-kit/gov/GOV-02-operating-model-and-service-catalogue.docx) |
| GOV-03 | Severity, Priority and SLA Standard | [Word (.docx)](../downloads/soc-kit/gov/GOV-03-severity-priority-and-sla-standard.docx) |
| GOV-04 | Escalation and Contact Matrix | [Word (.docx)](../downloads/soc-kit/gov/GOV-04-escalation-and-contact-matrix.docx) |
| GOV-05 | SOC RACI | [Word (.docx)](../downloads/soc-kit/gov/GOV-05-soc-raci.docx) |
| GOV-06 | Incident Response Policy | [Word (.docx)](../downloads/soc-kit/gov/GOV-06-incident-response-policy.docx) |
| GOV-07 | Log Management and Retention Policy | [Word (.docx)](../downloads/soc-kit/gov/GOV-07-log-management-and-retention-policy.docx) |
| GOV-08 | SOC Metrics and KPI Standard | [Word (.docx)](../downloads/soc-kit/gov/GOV-08-soc-metrics-and-kpi-standard.docx) |
| GOV-09 | SOC Roadmap and Maturity Plan | [Word (.docx)](../downloads/soc-kit/gov/GOV-09-soc-roadmap-and-maturity-plan.docx) |
| GOV-10 | Privacy and Data Handling in Investigations | [Word (.docx)](../downloads/soc-kit/gov/GOV-10-privacy-and-data-handling-in-investigations.docx) |
| GOV-11 | AI Use in the SOC Policy | [Word (.docx)](../downloads/soc-kit/gov/GOV-11-ai-use-in-the-soc-policy.docx) |

## Standard Operating Procedures

| ID | Document | Download |
|---|---|---|
| SOP-01 | Shift Start and Platform Health Check | [Word (.docx)](../downloads/soc-kit/sop/SOP-01-shift-start-and-platform-health-check.docx) |
| SOP-02 | Alert Queue Monitoring | [Word (.docx)](../downloads/soc-kit/sop/SOP-02-alert-queue-monitoring.docx) |
| SOP-03 | Alert Triage and Classification | [Word (.docx)](../downloads/soc-kit/sop/SOP-03-alert-triage-and-classification.docx) |
| SOP-04 | Alert Enrichment (IP, domain, URL, hash, user, host) | [Word (.docx)](../downloads/soc-kit/sop/SOP-04-alert-enrichment.docx) |
| SOP-05 | Severity Assignment and Escalation | [Word (.docx)](../downloads/soc-kit/sop/SOP-05-severity-assignment-and-escalation.docx) |
| SOP-06 | Shift Handover | [Word (.docx)](../downloads/soc-kit/sop/SOP-06-shift-handover.docx) |
| SOP-07 | On-Call and After-Hours Response | [Word (.docx)](../downloads/soc-kit/sop/SOP-07-on-call-and-after-hours-response.docx) |
| SOP-08 | Case Management (open, merge, run, close) | [Word (.docx)](../downloads/soc-kit/sop/SOP-08-case-management.docx) |
| SOP-09 | Daily, Weekly, Monthly, Quarterly and Annual Reporting | [Word (.docx)](../downloads/soc-kit/sop/SOP-09-daily-weekly-monthly-reporting.docx) |
| SOP-10 | False Positive Handling and Tuning Requests | [Word (.docx)](../downloads/soc-kit/sop/SOP-10-false-positive-handling-and-tuning.docx) |
| SOP-11 | Log Source Onboarding | [Word (.docx)](../downloads/soc-kit/sop/SOP-11-log-source-onboarding.docx) |
| SOP-12 | Log Source Health and Silent Source Response | [Word (.docx)](../downloads/soc-kit/sop/SOP-12-log-source-health-and-silent-source-response.docx) |
| SOP-13 | Detection Rule Lifecycle | [Word (.docx)](../downloads/soc-kit/sop/SOP-13-detection-rule-lifecycle.docx) |
| SOP-14 | Detection Testing with Atomic Red Team, MITRE Caldera and Infection Monkey | [Word (.docx)](../downloads/soc-kit/sop/SOP-14-detection-testing.docx) |
| SOP-15 | SIEM Platform Maintenance | [Word (.docx)](../downloads/soc-kit/sop/SOP-15-siem-platform-maintenance.docx) |
| SOP-16 | SOC Tool Access and Account Review | [Word (.docx)](../downloads/soc-kit/sop/SOP-16-soc-tool-access-and-account-review.docx) |
| SOP-17 | SOC Change Management | [Word (.docx)](../downloads/soc-kit/sop/SOP-17-soc-change-management.docx) |
| SOP-18 | EDR and XDR Alert Handling | [Word (.docx)](../downloads/soc-kit/sop/SOP-18-edr-and-xdr-alert-handling.docx) |
| SOP-19 | Host Isolation and Release | [Word (.docx)](../downloads/soc-kit/sop/SOP-19-host-isolation-and-release.docx) |
| SOP-20 | Endpoint Agent Deployment and Health | [Word (.docx)](../downloads/soc-kit/sop/SOP-20-endpoint-agent-deployment-and-health.docx) |
| SOP-21 | UEBA Anomaly Review | [Word (.docx)](../downloads/soc-kit/sop/SOP-21-ueba-anomaly-review.docx) |
| SOP-22 | Device Control and USB Exceptions | [Word (.docx)](../downloads/soc-kit/sop/SOP-22-device-control-and-usb-exceptions.docx) |
| SOP-23 | Reported Phishing Mailbox Handling | [Word (.docx)](../downloads/soc-kit/sop/SOP-23-reported-phishing-mailbox-handling.docx) |
| SOP-24 | Email Search and Purge | [Word (.docx)](../downloads/soc-kit/sop/SOP-24-email-search-and-purge.docx) |
| SOP-25 | Account Disable and Session Revocation | [Word (.docx)](../downloads/soc-kit/sop/SOP-25-account-disable-and-session-revocation.docx) |
| SOP-26 | Privileged Access Monitoring | [Word (.docx)](../downloads/soc-kit/sop/SOP-26-privileged-access-monitoring.docx) |
| SOP-27 | Firewall, WAF and Proxy Block Requests | [Word (.docx)](../downloads/soc-kit/sop/SOP-27-firewall-waf-and-proxy-block-requests.docx) |
| SOP-28 | Network IDS Alert Handling | [Word (.docx)](../downloads/soc-kit/sop/SOP-28-network-ids-alert-handling.docx) |
| SOP-29 | Cloud Security Alert Handling | [Word (.docx)](../downloads/soc-kit/sop/SOP-29-cloud-security-alert-handling.docx) |
| SOP-30 | Critical Vulnerability and Zero-Day Response | [Word (.docx)](../downloads/soc-kit/sop/SOP-30-critical-vulnerability-and-zero-day-response.docx) |
| SOP-31 | Threat Intelligence Feed Management | [Word (.docx)](../downloads/soc-kit/sop/SOP-31-threat-intelligence-feed-management.docx) |
| SOP-32 | IOC Lifecycle | [Word (.docx)](../downloads/soc-kit/sop/SOP-32-ioc-lifecycle.docx) |
| SOP-33 | Threat Advisory and Flash Reports | [Word (.docx)](../downloads/soc-kit/sop/SOP-33-threat-advisory-and-flash-reports.docx) |
| SOP-34 | Dark Web and Brand Monitoring | [Word (.docx)](../downloads/soc-kit/sop/SOP-34-dark-web-and-brand-monitoring.docx) |
| SOP-35 | Threat Hunt Execution | [Word (.docx)](../downloads/soc-kit/sop/SOP-35-threat-hunt-execution.docx) |
| SOP-36 | Evidence Collection and Chain of Custody | [Word (.docx)](../downloads/soc-kit/sop/SOP-36-evidence-collection-and-chain-of-custody.docx) |
| SOP-37 | Live Response and Triage Collection | [Word (.docx)](../downloads/soc-kit/sop/SOP-37-live-response-and-triage-collection.docx) |
| SOP-38 | Memory Acquisition | [Word (.docx)](../downloads/soc-kit/sop/SOP-38-memory-acquisition.docx) |
| SOP-39 | Disk Imaging | [Word (.docx)](../downloads/soc-kit/sop/SOP-39-disk-imaging.docx) |
| SOP-40 | Malware Sample Handling and Sandbox Analysis | [Word (.docx)](../downloads/soc-kit/sop/SOP-40-malware-sample-handling-and-sandbox-analysis.docx) |
| SOP-41 | Log Preservation and Legal Hold | [Word (.docx)](../downloads/soc-kit/sop/SOP-41-log-preservation-and-legal-hold.docx) |
| SOP-42 | Major Incident and War Room | [Word (.docx)](../downloads/soc-kit/sop/SOP-42-major-incident-and-war-room.docx) |
| SOP-43 | Incident Communication and Stakeholder Updates | [Word (.docx)](../downloads/soc-kit/sop/SOP-43-incident-communication-and-stakeholder-updates.docx) |
| SOP-44 | Post-Incident Review | [Word (.docx)](../downloads/soc-kit/sop/SOP-44-post-incident-review.docx) |
| SOP-45 | Tabletop Exercise | [Word (.docx)](../downloads/soc-kit/sop/SOP-45-tabletop-exercise.docx) |
| SOP-46 | Purple Team Exercise | [Word (.docx)](../downloads/soc-kit/sop/SOP-46-purple-team-exercise.docx) |
| SOP-47 | Analyst Onboarding | [Word (.docx)](../downloads/soc-kit/sop/SOP-47-analyst-onboarding.docx) |
| SOP-48 | Knowledge Base Maintenance | [Word (.docx)](../downloads/soc-kit/sop/SOP-48-knowledge-base-maintenance.docx) |
| SOP-49 | SOC Business Continuity | [Word (.docx)](../downloads/soc-kit/sop/SOP-49-soc-business-continuity.docx) |
| SOP-50 | Quality Assurance and Case Review | [Word (.docx)](../downloads/soc-kit/sop/SOP-50-quality-assurance-and-case-review.docx) |
| SOP-51 | AI-Assisted Triage and Human Review | [Word (.docx)](../downloads/soc-kit/sop/SOP-51-ai-assisted-triage-and-human-review.docx) |
| SOP-52 | Building and Running an AI Triage Agent | [Word (.docx)](../downloads/soc-kit/sop/SOP-52-building-and-running-an-ai-triage-agent.docx) |
| SOP-53 | Detection as Code Pipeline | [Word (.docx)](../downloads/soc-kit/sop/SOP-53-detection-as-code-pipeline.docx) |
| SOP-54 | Risk-Based Alerting | [Word (.docx)](../downloads/soc-kit/sop/SOP-54-risk-based-alerting.docx) |
| SOP-55 | Identity Threat Detection and Response | [Word (.docx)](../downloads/soc-kit/sop/SOP-55-identity-threat-detection-and-response.docx) |
| SOP-56 | Cloud Detection and Response and CNAPP Alerts | [Word (.docx)](../downloads/soc-kit/sop/SOP-56-cloud-detection-and-response-and-cnapp.docx) |
| SOP-57 | SaaS Security Monitoring | [Word (.docx)](../downloads/soc-kit/sop/SOP-57-saas-security-monitoring.docx) |
| SOP-58 | Deception, Honeytokens and Canaries | [Word (.docx)](../downloads/soc-kit/sop/SOP-58-deception-honeytokens-and-canaries.docx) |
| SOP-59 | Breach and Attack Simulation Programme | [Word (.docx)](../downloads/soc-kit/sop/SOP-59-breach-and-attack-simulation.docx) |
| SOP-60 | Continuous Threat Exposure Management | [Word (.docx)](../downloads/soc-kit/sop/SOP-60-continuous-threat-exposure-management.docx) |
| SOP-61 | Security Data Pipeline and Log Cost Management | [Word (.docx)](../downloads/soc-kit/sop/SOP-61-security-data-pipeline-and-log-cost-management.docx) |
| SOP-62 | Monitoring AI and LLM Applications | [Word (.docx)](../downloads/soc-kit/sop/SOP-62-monitoring-ai-and-llm-applications.docx) |
| SOP-63 | OT and IoT Security Monitoring | [Word (.docx)](../downloads/soc-kit/sop/SOP-63-ot-and-iot-security-monitoring.docx) |
| SOP-64 | Working with an MDR or Co-Managed SOC Provider | [Word (.docx)](../downloads/soc-kit/sop/SOP-64-working-with-an-mdr-or-co-managed-soc-provider.docx) |
| SOP-65 | DFIR Toolkit and Forensic Distributions | [Word (.docx)](../downloads/soc-kit/sop/SOP-65-dfir-toolkit-and-forensic-distributions.docx) |
| SOP-66 | Windows Host Compromise Investigation | [Word (.docx)](../downloads/soc-kit/sop/SOP-66-windows-host-compromise-investigation.docx) |
| SOP-67 | Linux Host Compromise Investigation | [Word (.docx)](../downloads/soc-kit/sop/SOP-67-linux-host-compromise-investigation.docx) |
| SOP-68 | Rapid Exposure and Emergency Patch Management | [Word (.docx)](../downloads/soc-kit/sop/SOP-68-rapid-exposure-and-emergency-patch-management.docx) |
| SOP-69 | Behavioural and Velocity-Based Detection for Automated Attacks | [Word (.docx)](../downloads/soc-kit/sop/SOP-69-behavioural-and-velocity-detection-for-automated-attacks.docx) |
| SOP-70 | Defending Your Own AI Agents and MCP Tools | [Word (.docx)](../downloads/soc-kit/sop/SOP-70-defending-your-own-ai-agents-and-mcp-tools.docx) |
| SOP-71 | Machine-Speed SOAR Auto-Containment | [Word (.docx)](../downloads/soc-kit/sop/SOP-71-machine-speed-soar-auto-containment.docx) |

## Incident Response Playbooks

| ID | Document | Download |
|---|---|---|
| PB-01 | Phishing | [Word (.docx)](../downloads/soc-kit/pb/PB-01-phishing.docx) |
| PB-02 | Business Email Compromise | [Word (.docx)](../downloads/soc-kit/pb/PB-02-business-email-compromise.docx) |
| PB-03 | Account Compromise | [Word (.docx)](../downloads/soc-kit/pb/PB-03-account-compromise.docx) |
| PB-04 | Brute Force and Password Spraying | [Word (.docx)](../downloads/soc-kit/pb/PB-04-brute-force.docx) |
| PB-05 | Credential Leak / Dark Web Exposure | [Word (.docx)](../downloads/soc-kit/pb/PB-05-credential-leak-dark-web.docx) |
| PB-06 | MFA Fatigue and MFA Bypass | [Word (.docx)](../downloads/soc-kit/pb/PB-06-mfa-fatigue-and-mfa-bypass.docx) |
| PB-07 | Impossible Travel and Suspicious Sign-in | [Word (.docx)](../downloads/soc-kit/pb/PB-07-impossible-travel-and-suspicious-sign-in.docx) |
| PB-08 | Malware and Infostealer | [Word (.docx)](../downloads/soc-kit/pb/PB-08-malware-infostealer.docx) |
| PB-09 | Ransomware | [Word (.docx)](../downloads/soc-kit/pb/PB-09-ransomware.docx) |
| PB-10 | Web Shell | [Word (.docx)](../downloads/soc-kit/pb/PB-10-web-shell.docx) |
| PB-11 | Web Application Attack | [Word (.docx)](../downloads/soc-kit/pb/PB-11-web-application-attack.docx) |
| PB-12 | Vulnerability Exploitation and Zero-Day | [Word (.docx)](../downloads/soc-kit/pb/PB-12-vulnerability-exploitation-and-zero-day.docx) |
| PB-13 | Data Exfiltration | [Word (.docx)](../downloads/soc-kit/pb/PB-13-data-exfiltration.docx) |
| PB-14 | Insider Threat | [Word (.docx)](../downloads/soc-kit/pb/PB-14-insider-threat.docx) |
| PB-15 | DDoS | [Word (.docx)](../downloads/soc-kit/pb/PB-15-ddos.docx) |
| PB-16 | Cloud Account Compromise | [Word (.docx)](../downloads/soc-kit/pb/PB-16-cloud-account-compromise.docx) |
| PB-17 | Cloud Storage Exposure | [Word (.docx)](../downloads/soc-kit/pb/PB-17-cloud-storage-exposure.docx) |
| PB-18 | Cryptomining and Cryptojacking | [Word (.docx)](../downloads/soc-kit/pb/PB-18-cryptomining-and-cryptojacking.docx) |
| PB-19 | Lateral Movement | [Word (.docx)](../downloads/soc-kit/pb/PB-19-lateral-movement.docx) |
| PB-20 | Privilege Escalation | [Word (.docx)](../downloads/soc-kit/pb/PB-20-privilege-escalation.docx) |
| PB-21 | Credential Dumping | [Word (.docx)](../downloads/soc-kit/pb/PB-21-credential-dumping.docx) |
| PB-22 | Command and Control Beaconing | [Word (.docx)](../downloads/soc-kit/pb/PB-22-command-and-control-beaconing.docx) |
| PB-23 | DNS Tunnelling | [Word (.docx)](../downloads/soc-kit/pb/PB-23-dns-tunnelling.docx) |
| PB-24 | Living off the Land and Suspicious Scripts | [Word (.docx)](../downloads/soc-kit/pb/PB-24-living-off-the-land-and-suspicious-scripts.docx) |
| PB-25 | Log Clearing and Defence Evasion | [Word (.docx)](../downloads/soc-kit/pb/PB-25-log-clearing-and-defence-evasion.docx) |
| PB-26 | Rogue Admin and Unauthorised Account | [Word (.docx)](../downloads/soc-kit/pb/PB-26-rogue-admin-and-unauthorised-account.docx) |
| PB-27 | Unauthorised Scanning and Reconnaissance | [Word (.docx)](../downloads/soc-kit/pb/PB-27-unauthorised-scanning-and-reconnaissance.docx) |
| PB-28 | Lost or Stolen Device | [Word (.docx)](../downloads/soc-kit/pb/PB-28-lost-or-stolen-device.docx) |
| PB-29 | USB and Removable Media | [Word (.docx)](../downloads/soc-kit/pb/PB-29-usb-and-removable-media.docx) |
| PB-30 | Supply Chain Compromise | [Word (.docx)](../downloads/soc-kit/pb/PB-30-supply-chain-compromise.docx) |
| PB-31 | Secrets Leaked in Code Repositories | [Word (.docx)](../downloads/soc-kit/pb/PB-31-secrets-leaked-in-code-repositories.docx) |
| PB-32 | API Abuse | [Word (.docx)](../downloads/soc-kit/pb/PB-32-api-abuse.docx) |
| PB-33 | Container and Kubernetes Compromise | [Word (.docx)](../downloads/soc-kit/pb/PB-33-container-and-kubernetes-compromise.docx) |
| PB-34 | AI and LLM Abuse | [Word (.docx)](../downloads/soc-kit/pb/PB-34-ai-and-llm-abuse.docx) |
| PB-35 | SIM Swap | [Word (.docx)](../downloads/soc-kit/pb/PB-35-sim-swap.docx) |
| PB-36 | Wiper and Destructive Attack | [Word (.docx)](../downloads/soc-kit/pb/PB-36-wiper-and-destructive-attack.docx) |
| PB-37 | Rootkit and Bootkit | [Word (.docx)](../downloads/soc-kit/pb/PB-37-rootkit-and-bootkit.docx) |
| PB-38 | Rogue Wi-Fi and Network Device | [Word (.docx)](../downloads/soc-kit/pb/PB-38-rogue-wifi-and-network-device.docx) |
| PB-39 | Third-Party and Vendor Breach | [Word (.docx)](../downloads/soc-kit/pb/PB-39-third-party-and-vendor-breach.docx) |
| PB-40 | Website Defacement | [Word (.docx)](../downloads/soc-kit/pb/PB-40-website-defacement.docx) |
| PB-41 | Deepfake Voice or Video Fraud | [Word (.docx)](../downloads/soc-kit/pb/PB-41-deepfake-voice-or-video-fraud.docx) |
| PB-42 | OAuth Consent Phishing and Token Theft | [Word (.docx)](../downloads/soc-kit/pb/PB-42-oauth-consent-phishing-and-token-theft.docx) |
| PB-43 | SaaS Application Compromise | [Word (.docx)](../downloads/soc-kit/pb/PB-43-saas-application-compromise.docx) |
| PB-44 | AI Agent or Automation Compromise | [Word (.docx)](../downloads/soc-kit/pb/PB-44-ai-agent-or-automation-compromise.docx) |
| PB-45 | Honeytoken or Canary Triggered | [Word (.docx)](../downloads/soc-kit/pb/PB-45-honeytoken-or-canary-triggered.docx) |
| PB-46 | Session Hijacking and Adversary-in-the-Middle Phishing | [Word (.docx)](../downloads/soc-kit/pb/PB-46-session-hijacking-and-adversary-in-the-middle-phishing.docx) |
| PB-47 | Autonomous and Agentic Attack Detected | [Word (.docx)](../downloads/soc-kit/pb/PB-47-autonomous-and-agentic-attack.docx) |

## Forms, Reports and Records

| ID | Document | Download |
|---|---|---|
| TPL-01 | Daily Shift Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-01-daily-shift-report.docx) |
| TPL-02 | Shift Handover | [Word (.docx)](../downloads/soc-kit/tpl/TPL-02-shift-handover.docx) |
| TPL-03 | Weekly SOC Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-03-weekly-soc-report.docx) |
| TPL-04 | Monthly SOC Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-04-monthly-soc-report.docx) |
| TPL-05 | Quarterly Executive Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-05-quarterly-executive-report.docx) |
| TPL-06 | Annual SOC Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-06-annual-soc-report.docx) |
| TPL-07 | Incident Report: Initial Notification | [Word (.docx)](../downloads/soc-kit/tpl/TPL-07-incident-report-initial-notification.docx) |
| TPL-08 | Incident Report: Final | [Word (.docx)](../downloads/soc-kit/tpl/TPL-08-incident-report-final.docx) |
| TPL-09 | Incident Timeline and Decision Log | [Word (.docx)](../downloads/soc-kit/tpl/TPL-09-incident-timeline-and-decision-log.docx) |
| TPL-10 | Post-Incident Review | [Word (.docx)](../downloads/soc-kit/tpl/TPL-10-post-incident-review.docx) |
| TPL-11 | Situation Report (sitrep) for Stakeholders | [Word (.docx)](../downloads/soc-kit/tpl/TPL-11-situation-report.docx) |
| TPL-12 | Evidence Chain of Custody Form | [Word (.docx)](../downloads/soc-kit/tpl/TPL-12-evidence-chain-of-custody-form.docx) |
| TPL-13 | Forensic Acquisition Record | [Word (.docx)](../downloads/soc-kit/tpl/TPL-13-forensic-acquisition-record.docx) |
| TPL-14 | Malware Analysis Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-14-malware-analysis-report.docx) |
| TPL-15 | Threat Hunt Record | [Word (.docx)](../downloads/soc-kit/tpl/TPL-15-threat-hunt-record.docx) |
| TPL-16 | Hunt Hypothesis Request | [Word (.docx)](../downloads/soc-kit/tpl/TPL-16-hunt-hypothesis-request.docx) |
| TPL-17 | Threat Intelligence Flash Advisory | [Word (.docx)](../downloads/soc-kit/tpl/TPL-17-threat-intelligence-flash-advisory.docx) |
| TPL-18 | Threat Landscape Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-18-threat-landscape-report.docx) |
| TPL-19 | IOC Submission | [Word (.docx)](../downloads/soc-kit/tpl/TPL-19-ioc-submission.docx) |
| TPL-20 | Vulnerability Advisory | [Word (.docx)](../downloads/soc-kit/tpl/TPL-20-vulnerability-advisory.docx) |
| TPL-21 | Detection Rule Request | [Word (.docx)](../downloads/soc-kit/tpl/TPL-21-detection-rule-request.docx) |
| TPL-22 | Detection Rule Documentation | [Word (.docx)](../downloads/soc-kit/tpl/TPL-22-detection-rule-documentation.docx) |
| TPL-23 | Tuning and Exception Request | [Word (.docx)](../downloads/soc-kit/tpl/TPL-23-tuning-and-exception-request.docx) |
| TPL-24 | Risk Acceptance | [Word (.docx)](../downloads/soc-kit/tpl/TPL-24-risk-acceptance.docx) |
| TPL-25 | Change Request | [Word (.docx)](../downloads/soc-kit/tpl/TPL-25-change-request.docx) |
| TPL-26 | Log Source Onboarding Request | [Word (.docx)](../downloads/soc-kit/tpl/TPL-26-log-source-onboarding-request.docx) |
| TPL-27 | SOC Tool Access Request | [Word (.docx)](../downloads/soc-kit/tpl/TPL-27-soc-tool-access-request.docx) |
| TPL-28 | On-Call Log | [Word (.docx)](../downloads/soc-kit/tpl/TPL-28-on-call-log.docx) |
| TPL-29 | Tabletop Exercise Pack | [Word (.docx)](../downloads/soc-kit/tpl/TPL-29-tabletop-exercise-pack.docx) |
| TPL-30 | Purple Team Test Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-30-purple-team-test-report.docx) |
| TPL-31 | DFIR Investigation Report | [Word (.docx)](../downloads/soc-kit/tpl/TPL-31-dfir-investigation-report.docx) |
| TPL-32 | Agentic Offensive Framework Threat Profile | [Word (.docx)](../downloads/soc-kit/tpl/TPL-32-agentic-offensive-framework-threat-profile.docx) |

## Related pages

- [SOC Training](../training/index.md)
- [Daily routine](../02-daily-operations/daily-routine.md)
- [Playbooks](../04-playbooks/index.md)
- [Templates](../09-templates/index.md)
