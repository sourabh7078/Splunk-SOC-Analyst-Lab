# Day 18 - Brute Force and Password Spraying Detection

## Date
18 December 2026

## Objective
Develop, tune and validate authentication attack detection
rules using Splunk Enterprise and Windows Security logs.

## Lab Environment

- Splunk Enterprise: 10.6.2.5
- Splunk Server: Ubuntu
- Splunk IP: 192.168.170.135
- Windows Endpoint: DESKTOP-BK0PE44
- Domain Controller: TN-DC01
- Index: soc_lab
- Sourcetype: XmlWinEventLog:Security
- Windows Event IDs: 4624 and 4625

## Practical Activities

- Windows authentication log validation
- Raw XML field extraction using rex
- Source IP, username and destination extraction
- Brute force detection
- Password spraying detection
- Distributed brute force detection
- Synthetic detection testing
- Seven-day authentication baseline analysis
- Threshold tuning and false-positive analysis
- Scheduled alert configuration
- Splunk REST API verification
- Scheduler execution validation
- Positive synthetic alert firing
- Temporary alert cleanup

## MITRE ATT&CK Mapping

| Technique ID | Technique |
|---|---|
| T1110 | Brute Force |
| T1110.001 | Password Guessing |
| T1110.003 | Password Spraying |

## Detection Thresholds

| Detection | Threshold | Window | Severity |
|---|---|---|---|
| Repeated Failures | 3-9 failures | 5 minutes | Low |
| Brute Force | 10-19 failures | 5 minutes | Medium |
| Brute Force | 20+ failures | 5 minutes | High |
| Password Spraying | 5+ unique users | 10 minutes | High |
| Distributed Brute Force | 5+ IPs and 10+ failures | 10 minutes | High |

## Validation Results

| Test | Result | Status |
|---|---|---|
| Initial Log Ingestion | 41029 events | PASS |
| Security Event Extraction | 7970 events | PASS |
| Successful Logons | 224 events | PASS |
| Seven-Day Failure Baseline | 14 failures | PASS |
| Maximum Failures Per Window | 4 | PASS |
| Brute Force Medium Test | 12 failures | PASS |
| Brute Force High Test | 25 failures | PASS |
| Password Spraying Test | 6 unique users | PASS |
| Distributed Brute Force | 6 IPs and 12 failures | PASS |
| SOC Alert Scheduler | 0.175 seconds | PASS |
| Synthetic Alert Scheduler | 0.051 seconds | PASS |
| Synthetic Alert Firing | 1 triggered alert | PASS |
| REST API Update | HTTP 200 | PASS |
| Temporary Alert Cleanup | Disabled | PASS |

## Final Alert Status

- SOC - Windows Brute Force Detection: Enabled
- TEST - Synthetic Brute Force Alert: Disabled

## Skills Demonstrated

- Security Monitoring
- SPL Detection Engineering
- Authentication Log Analysis
- MITRE ATT&CK Mapping
- Detection Threshold Tuning
- False Positive Analysis
- Alert Management
- REST API Administration
- SOC Incident Triage

## Limitations

Positive detection tests used synthetic telemetry.
No actual password attack was performed during these tests.
The original Windows monitoring alert was scheduled successfully,
but positive end-to-end firing remains unverified.
Thresholds are provisional and based on limited lab data.
Fixed time windows may miss attempts across window boundaries.
Password spraying and distributed brute force rules were tested
as searches but were not deployed as scheduled alerts.

## Repository Structure

- Config: Alert configuration
- Notes: Findings, response playbook and interview questions
- SPL: Detection and validation searches
- Screenshots: Practical evidence

## Author

Sourabh Kumar Saw
