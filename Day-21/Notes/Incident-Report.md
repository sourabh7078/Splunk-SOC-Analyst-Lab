# SOC Incident Investigation Report

## Incident Information

- Incident ID: SOC-DAY21-001
- Date: 26 December 2026
- Host: DESKTOP-BK0PE44
- Target account: HACKER
- Source IP: 127.0.0.1
- Logon type: 2 (Interactive)
- Failed event ID: 4625
- Successful event ID: 4624

## Investigation Summary

Authentication analysis returned 12 events:
8 successful logins and 4 failed logins.

Four consecutive failed logins were followed by
a successful login within the five-minute correlation window.

## Timeline (UTC)

| Time | Activity |
|---|---|
| 13:50:30.241 | Failed login |
| 13:50:32.178 | Failed login |
| 13:50:34.299 | Failed login |
| 13:50:36.398 | Failed login |
| 13:50:50.923 | Successful login |

## Findings

- Failed-login burst duration: 6.157 seconds.
- Last failure to success: 14.525 seconds.
- Correlation results: 1.
- Correlation severity label: High.
- Scheduled alert severity: Medium.
- Candidate MITRE ATT&CK mapping: T1110.001.

## Classification

Potential benign positive if confirmed as authorized
lab testing. Account compromise was not established.
No external source IP was observed in this sequence.

## Recommended Action

Confirm authorized test activity, preserve evidence,
and document the investigation.
