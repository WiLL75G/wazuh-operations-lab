# Wazuh Operations Lab

**SIEM Operations | Endpoint Monitoring | SOC Investigations | MSSP Operations**

An independent cybersecurity lab demonstrating Wazuh deployment validation, endpoint troubleshooting, Windows telemetry collection, security investigations and simulated MSSP customer operations.

## Lab Environment

| Component | Configuration |
|---|---|
| Platform | Wazuh 4.14.6 |
| Deployment | Single-node Docker |
| Host | MacBook Air M2 |
| Endpoint | Windows 11 ARM64 |
| Agent | Wazuh 4.14.9 |
| Telemetry | Windows Event Logs, Sysmon, PowerShell, FIM |
| Investigation | Wazuh Threat Hunting |

## Project Modules

| Module | Focus | Status |
|---|---|---|
| [01](module-01-architecture-deployment/README.md) | Architecture and Deployment Validation | Completed |
| [02](module-02-agent-troubleshooting/README.md) | Windows Agent Troubleshooting | Completed |
| [03](module-03-log-ingestion/README.md) | Windows Log Collection | Completed |
| [04](module-04-file-integrity-monitoring/README.md) | File Integrity Monitoring | Completed |
| [05](module-05-soc-investigations/README.md) | Joint SOC × DFIR Investigations | Completed |
| [06](module-06-customer-operations/README.md) | Customer Operations and Reporting | Exercise Completed |
| 07 | Blind Wazuh Operations Assessment | Pending |

**Progress: 6 of 7 modules completed.**

## Verified Technical Outcomes

| Area | Verified Outcome |
|---|---|
| Deployment | Validated Manager, Indexer, Dashboard and endpoint connectivity. |
| Agent Troubleshooting | Recovered a deliberately interrupted Windows agent service. |
| Log Ingestion | Corrected missing PowerShell event collection and verified Event IDs 40962 and 4104. |
| File Integrity Monitoring | Validated file creation, modification and deletion through Wazuh Rules 554, 550 and 553. |
| SOC Investigation | Reconstructed PowerShell process ancestry using Sysmon Event ID 1 and Wazuh Rule 92027. |
| Alert Triage | Investigated 12 matching alerts involving sdbinst.exe, correlating process, service, hash and signature evidence. |

## Investigation Outcomes

| Case | Investigation | Disposition |
|---|---|---|
| M05-001 | PowerShell Process Execution | Benign True Positive |
| M06-001 | Application Compatibility Database Execution | Open — Pending Validation |

Case M06-001 contained evidence consistent with legitimate Windows activity. However, execution authorization and the exact initiating service remain unverified.

## Simulated MSSP Operations

- Customer alert intake and priority assessment.
- SLA acknowledgment deadline calculation.
- Internal technical investigation and analyst handoff.
- Nontechnical customer incident reporting.
- Evidence-based escalation and disposition reasoning.

## Technical Competencies

- SIEM deployment and operational validation
- Endpoint agent troubleshooting
- Windows security telemetry analysis
- Alert triage and process correlation
- File integrity monitoring
- Hash and digital signature verification
- Incident documentation and customer reporting

## Evidence Gaps and Scope

- Manager-side agent disconnection was not captured.
- PowerShell Event ID 4104 ingestion was verified, but alert generation was not demonstrated.
- FIM metadata did not establish human actor attribution.
- Dedicated Linux investigations and production clustering were outside the tested scope.
- Customer operations were simulated; real multitenancy and contractual SLA compliance were not tested.

Each completed module contains investigation documentation and supporting lab evidence. Detailed competency assessments are maintained in the `assessments/` directory.


SOC Investigations | Wazuh Operations | Detection Engineering

[LinkedIn](https://linkedin.com/in/WilliamInCyber) | [GitHub](https://github.com/WiLL75G)

*Independent, evidence-based cybersecurity laboratory project.*
