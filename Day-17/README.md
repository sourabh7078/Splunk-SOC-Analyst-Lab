# Day 17 - Windows Authentication Monitoring

## Project Overview

Hands-on SOC Analyst investigation using Splunk Enterprise
to monitor Windows authentication events, detect repeated
failed logons and correlate failures with successful logons.

## Lab Environment

| Component | Details |
|---|---|
| SIEM | Splunk Enterprise |
| Index | soc_lab |
| Endpoint | DESKTOP-BK0PE44 |
| Log Source | Windows Security |
| Event IDs | 4624 and 4625 |

## Objectives

- Validate Windows Security log ingestion.
- Extract authentication fields from raw XML.
- Investigate successful and failed logons.
- Aggregate failures by user, host, source IP and time.
- Implement threshold-based detection.
- Correlate failed and successful authentication.
- Classify Windows logon contexts.
- Document investigation findings and limitations.

## Investigation Results

| Parameter | Result |
|---|---|
| Target Account | HACKER |
| Source IP | 127.0.0.1 |
| Failed Logons | 4 |
| Correlated Successful Logon | 1 |
| Logon Type | 2 - Interactive |
| Failure Reason | Incorrect Password |
| Detection Window | 5 Minutes |
| Detection Threshold | 3 Attempts |
| Last Failure to Success | 20.440 Seconds |
| Lab Severity | Medium |

## Authentication Statistics

| Logon Context | Successful | Failed | Total |
|---|---:|---:|---:|
| Service | 190 | 0 | 190 |
| Interactive | 12 | 4 | 16 |
| CachedInteractive | 6 | 0 | 6 |
| Total | 208 | 4 | 212 |

- Overall Failure Rate: 1.89%
- Interactive Failure Rate: 25%

## Detection Engineering

- Raw XML field extraction using rex.
- Time-based aggregation using bin and stats.
- Threshold-based detection using where and eval.
- Rolling correlation using streamstats.
- Logon context classification using case().

## MITRE ATT&CK Mapping

- Tactic: Credential Access
- Potential Technique: T1110.001 - Password Guessing

## Troubleshooting Experience

- Investigated zero-result EventCode searches.
- Extracted Event IDs directly from raw XML.
- Resolved streamstats parameter compatibility error.
- Validated corrected correlation search.

## Investigation Limitations

- Domain Controller troubleshooting excluded.
- Loopback IP does not establish attacker identity.
- Account compromise is not confirmed.
- Detection thresholds are lab-specific.
- Scheduled alerts were not configured.
- Statistics reflect the selected search window.

## Project Resources

- [SPL Queries](SPL/Day17-Authentication-Monitoring.spl)
- [Investigation Report](Notes/Day17-Investigation-Report.md)
- [Interview Questions and Answers](Notes/Day17-Interview-QA.md)
- [Practical Screenshots](Screenshots/)

## Skills Developed

- Windows Authentication Monitoring
- Security Event Log Analysis
- SPL Field Extraction
- Brute-Force Detection Logic
- Authentication Event Correlation
- SOC Alert Investigation
- MITRE ATT&CK Mapping
- Incident Documentation

## Conclusion

Successfully validated authentication monitoring and
failure-to-success correlation in Splunk Enterprise.

Four failed interactive logons were followed by a successful
logon 20.440 seconds after the last failure.

Detection validated. Malicious intent remains unconfirmed.

## Author

Sourabh Kumar Saw
