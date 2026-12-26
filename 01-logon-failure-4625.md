# Report 01 — Logon Failure Monitoring (4625) & Live Ingestion Verification

- Date: 2026-12-26
- Endpoint: Windows 11 Pro 25H2 (<LAB-HOST>, Agent 001)
- Platform: Wazuh 5.0.0 (Threat Hunting → Findings)
- Verdict: Benign True Positive (BTP)

## Objective
Verify that Windows authentication auditing (Audit Logon: Success and Failure) captures failed/successful logon activity and delivers alerts promptly to Wazuh without ingestion lag.

## Initial Gap Identified
Earlier in lab setup, failed logon events (4625) were not captured because the corresponding Windows auditing policy was disabled. Once Audit Logon was set to Success and Failure, authentication telemetry began flowing normally.

## Live Validation Observed
During a controlled failed-then-successful logon test on <LAB-USER> (2026-12-26, 20:54:24–20:54:34 local time, UTC+3), Wazuh recorded the sequence immediately:
- 3× Logon failed - <LAB-USER>
- 1× Explicit credentials used on this host - <LAB-USER>
- 1× Successful user authentication - <LAB-USER>
- 2× User logged out - <LAB-USER>

## Key Takeaways
- Real-time delivery confirmed — no significant ingestion delay existed between the Windows endpoint and Wazuh.
- Authorized lab tests are classified as **Benign True Positive (BTP)**: the rule fired accurately, and the activity was intentional and authorized.
