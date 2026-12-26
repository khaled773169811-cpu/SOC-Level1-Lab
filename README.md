# SOC-Level1-Lab

SOC Level 1 practical home lab documentation using Wazuh 5.0.0 (All-in-One on Ubuntu inside VMware Workstation) to monitor a Windows 11 Pro 25H2 endpoint (Agent 001).

## Lab Architecture
- SIEM / Manager: Wazuh 5.0.0 (Ubuntu VM on VMware Workstation)
- Monitored Endpoint: Microsoft Windows 11 Pro 25H2 (<LAB-HOST>, Agent 001 — PowerShell & Event Viewer)
- Active Agent Collection: Windows Security channel via eventchannel, SCA enabled (<enabled>yes</enabled>), Registry/FIM monitoring

## OPSEC & Sanitization Legend
All hostnames, internal IPs, account names, and sensitive identifiers are redacted before publication:
- <LAB-HOST> — Monitored Windows 11 Pro endpoint hostname (<LAB-HOST>$ = machine/SYSTEM account)
- <LAB-USER> — Local lab user account
- <WAZUH-SERVER-IP> — Internal VMware host-only/NAT address of the Wazuh Manager
- S-1-5-21-<REDACTED>-1001 — Redacted domain/machine SID segment

## Week 1 — Core Skills
- Linux Log Analysis: tail, grep, cut, awk
- Windows PowerShell: Get-Process (Path vs ProcessName), Get-NetTCPConnection (RemoteAddress, OwningProcess)
- Frameworks: Cyber Kill Chain & MITRE ATT&CK (T1036 Masquerading, T1110 Brute Force)
- Windows Event IDs:
  - 4624: Successful Logon
  - 4625: Failed Logon
  - 4634: Account Logoff (Session End)
  - 4648: Logon Using Explicit Credentials
  - 4688: Process Creation
  - 4719: Audit Policy Change
  - 7045: Service Installed (Persistence)

## Completed Investigations & Lab Reports
| # | Report | Focus | Verdict / Outcome |
| :-: | :--- | :--- | :--- |
| 01 | [Logon Failure Monitoring (4625)](reports/01-logon-failure-4625.md) | Live authentication auditing & ingestion check | Benign True Positive (BTP) — real-time delivery verified |
| 02 | [Audit Policy Persistence (4719)](reports/02-audit-policy-4719.md) | Investigating policy resets after gpupdate /force | Benign True Positive (BTP) — 8 policies persisted via gpedit.msc |
| 03 | [Process Creation Visibility (4688)](reports/03-process-creation-4688.md) | Command-line logging across Windows, ossec.conf & Wazuh | Verified end-to-end (~3.6 s ingestion latency) |
| 04 | [Connectify Alert Triage](reports/04-connectify-false-positive.md) | High-frequency system-process-name alert analysis | Confirmed False Positive (FP) — tuning plan defined |
| 05 | [Vulnerability Detection Triage](reports/05-vulnerability-triage.md) | Prioritizing 77 Critical findings (2,457 total) | Action plan separating Fixed in vs no fixed version yet |

> Additional Baseline Note: A recurring Defender\Policy Manager alert observed earlier in the lab was scoped to the initial agent enrollment window (~5 days).

## Roadmap
- [x] Wazuh 5.0.0 deployment & Windows Agent 001 enrollment
- [x] Windows Security auditing baseline & gpedit.msc persistence (8 subcategories)
- [x] Process Creation (4688) command-line capture & ossec.conf inspection
- [x] Alert triage (BTP vs Confirmed FP) & Vulnerability prioritization
- [ ] Custom Wazuh Rules & Decoders (suspicious 4688 commands + Connectify tuning)
- [ ] Practical FIM lab (file & registry persistence testing)
- [ ] MITRE ATT&CK dashboard mapping
- [ ] End-to-end attack simulation & Incident Investigation Timeline
