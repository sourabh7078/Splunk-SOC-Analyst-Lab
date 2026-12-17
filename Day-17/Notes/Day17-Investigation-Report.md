# Day 17 - Authentication Monitoring Investigation

## Analyst Information
- Analyst: Sourabh Kumar Saw
- Date: 17 December 2026
- Platform: Splunk Enterprise
- Index: soc_lab
- Host: DESKTOP-BK0PE44

## Objective
Investigate Windows authentication events, identify repeated
failed logons and correlate failures with successful authentication.

## Investigation Findings
- Target Account: HACKER
- Source IP: 127.0.0.1
- Event ID 4625: 4 failed logons
- Correlated Event ID 4624: 1 successful logon
- Logon Type: 2 (Interactive)
- Failure Status: 0xC000006D
- Failure SubStatus: 0xC000006A
- Failure Reason: Incorrect password
- Detection Window: 5 minutes
- Detection Threshold: 3 failed attempts
- Initial Detection Severity: Low
- Correlation Severity: Medium

## Event Timeline
All timestamps are as displayed in Splunk.

| Time | Event ID | Activity |
|---|---|---|
| 17:19:49.444 | 4625 | Failed Logon |
| 17:19:53.178 | 4625 | Failed Logon |
| 17:19:55.062 | 4625 | Failed Logon |
| 17:19:56.546 | 4625 | Failed Logon |
| 17:20:16.986 | 4624 | Successful Logon |

- Failure duration: 7.102 seconds
- Last failure to success: 20.440 seconds
- First failure to success: 27.542 seconds

## Authentication Statistics

| Logon Context | Successful | Failed | Total |
|---|---:|---:|---:|
| Service | 190 | 0 | 190 |
| Interactive | 12 | 4 | 16 |
| CachedInteractive | 6 | 0 | 6 |
| Total | 208 | 4 | 212 |

- Overall failure rate: 1.89%
- Interactive failure rate: 25%
- Network logons: Not observed in selected search window

## Detection Engineering
- Raw XML field extraction using rex
- Five-minute aggregation using bin and stats
- Threshold-based detection using where and eval
- Rolling time-window correlation using streamstats
- Logon context classification using case()

## Troubleshooting
The initial EventCode search returned zero results.
Raw XML extraction successfully identified authentication events.

The initial correlation query failed because current=f
was incompatible with time_window=5m.
Changing current=t resolved the error.

## MITRE ATT&CK Mapping
- Tactic: Credential Access
- Potential Technique: T1110.001 - Password Guessing
- Malicious activity is not confirmed.

## False Positive Scenarios
- Incorrect password entered by a legitimate user
- Authorized authentication testing
- Local account authentication errors

## Investigation Limitations
- Investigation limited to the monitored Windows endpoint.
- Domain Controller troubleshooting excluded.
- Loopback IP does not establish attacker identity.
- Detection thresholds and severity are lab-specific.
- Search statistics depend on the selected time range.
- Missing source IP events are excluded from correlation.
- Account compromise is not confirmed.
- Detection searches were tested; scheduled alerts were not created.

## Conclusion
Successfully implemented Windows authentication monitoring,
failed logon aggregation, threshold-based detection,
failure-to-success correlation and logon classification.

Four failed local interactive logons were followed by
a successful logon within 20.440 seconds of the last failure.

Investigation outcome: Detection validated.
Malicious intent remains unconfirmed.
