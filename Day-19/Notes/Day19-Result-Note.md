# Day 19 - Result Note

## Objective
Detect suspicious PowerShell execution, encoded commands,
and unusual parent-child process relationships using Splunk.

## Lab Environment
- Date: 20 December 2026
- SIEM: Splunk Enterprise
- Index: soc_lab
- Endpoint: DESKTOP-BK0PE44
- Log Collector: Splunk Universal Forwarder

## Observed Results

| Detection | Event Count |
|---|---:|
| PowerShell Operational | 336 |
| PowerShell 4104 | 297 |
| Security 4688 | 2763 |
| Sysmon Event ID 1 | 2480 |
| Encoded Command Detection | 1 |
| Encoded Script Block Matches | 2 |
| Parent-Child Hunting | 2 |
| Filtered Correlation Events | 16 |
| Fully Correlated Processes | 3 |

Counts were recorded from separate search snapshots.

## Final Correlation

| PID | Detection | Duration |
|---|---|---:|
| 11532 | Parent-Child | 1.215 seconds |
| 384 | Parent-Child | 0.794 seconds |
| 15880 | Encoded Command | 0.364 seconds |

All three processes matched Event IDs 1, 4104 and 4688.

## Key Findings
- PowerShell Script Block Logging was enabled.
- Process creation auditing was enabled.
- Command-line auditing was enabled.
- Missing Event ID fields were extracted from raw XML.
- Encoded PowerShell execution was detected.
- Parent-child relationships were identified.
- Multi-source process correlation was validated.

## Conclusion
All practical detection objectives were achieved using
authorized benign test commands.

Classification: Benign - Authorized Lab Activity.
