# Day 20 - Network Activity and Correlation

## Project Overview

Hands-on SOC investigation using Splunk Enterprise, Sysmon, Windows and Linux network telemetry.

## Key Achievements

- Validated Sysmon Event ID 3 network monitoring.
- Correlated Event IDs 1 and 3 using hostname and ProcessGuid.
- Identified PID reuse across multiple process instances.
- Performed controlled Windows and Linux connectivity tests.
- Validated six network monitoring dashboard searches.
- Investigated destination IPs, ports and protocols.
- Identified missing telemetry and data quality limitations.

## Observed Results

| Metric | Result |
|---|---:|
| Latest outbound events | 14,684 |
| TCP events | 4,868 |
| UDP events | 9,772 |
| Unmatched ProcessGuid groups | 40 |
| Linux network-related events | 290 |
| Evidence screenshots | 30 |

Counts represent separate search snapshots.

## Project Resources

- [SPL Queries](SPL/)
- [Documentation](Notes/)
- [Screenshots](Screenshots/)
- [Investigation Report](Notes/Investigation-Report.md)
- [Interview Questions](Notes/Interview-QA.md)
- [Data Gaps and Limitations](Notes/Data-Gaps-and-Limitations.md)

## Key Learning

A missing event is not proof that activity did not occur.

## Status

Core network analysis and process correlation validated.

Combined dashboard deployment, CSV exports and bucket health investigation remain pending.
