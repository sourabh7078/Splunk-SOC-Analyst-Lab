# Day 19 - PowerShell and Process Detection

## Project Overview
Hands-on SOC detection engineering using Splunk,
Windows Security logs, PowerShell and Sysmon.

## Objectives
- Collect PowerShell Operational events.
- Validate Script Block Logging.
- Monitor Security process creation events.
- Detect encoded PowerShell commands.
- Investigate parent-child process relationships.
- Correlate multiple Windows log sources.

## Tools and Technologies
- Splunk Enterprise
- Splunk Universal Forwarder
- Windows PowerShell
- Windows Security Auditing
- Sysmon
- SPL
- MITRE ATT&CK

## Detection Results

| Metric | Result |
|---|---:|
| PowerShell 4104 Events | 297 |
| Security 4688 Events | 2763 |
| Sysmon Process Events | 2480 |
| Filtered Correlation Events | 16 |
| Fully Correlated Processes | 3 |
| Required Event Types per Process | 3 |

## Repository Structure
- SPL/ - Nine detection and investigation queries
- Notes/ - Investigation reports and interview questions
- Screenshots/ - Lab screenshots
- Evidence/ - Reviewed CSV evidence

## Skills Demonstrated
- Endpoint threat hunting
- PowerShell monitoring
- Process creation analysis
- XML field extraction
- Detection engineering
- Multi-source event correlation
- SOC investigation and reporting

## Safety
All tests used harmless markers in an authorized
lab environment. No malicious payloads were executed.

## Status
Practical Lab: Completed
Documentation: Completed
Evidence Review: Pending
