# SOC-Level1-Lab
SOC Level 1 Practical lab documentation

## Environment
- Host: Windows 11 (PowerShell)
- Lab VM: DESKTOP-KCO22HS (Agent 001 — Wazuh 5.0.0)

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
  - 7045: Service Installed (Persistence)
  - 1102: Audit Log Cleared (Defense Evasion)
