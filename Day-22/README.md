# Day 22 - Detection Engineering & MITRE ATT&CK

## Overview

Date: 01 January 2027

Developed three SPL-based security detections using Windows
Security and Sysmon telemetry in Splunk Enterprise.

## Objectives

- Develop and validate security detection rules.
- Map observed behaviors to MITRE ATT&CK.
- Validate detection thresholds using synthetic unit tests.
- Document prerequisites, false positives and blind spots.
- Collect reproducible validation evidence.

## Lab Environment

- SIEM: Splunk Enterprise
- Index: soc_lab
- Endpoint: DESKTOP-BK0PE44
- Operating System: Windows 11 Pro
- Data Sources: Windows Security and Sysmon

## Detection Summary

| Detection ID | Detection | MITRE ID | Severity |
|---|---|---|---|
| DET-022-01 | Potential Brute Force | T1110 | Medium |
| DET-022-02 | Encoded PowerShell | T1059.001 | Medium |
| DET-022-03 | System Information Discovery | T1082 | Low |

## Verified Results

- Initial telemetry validation: 7,581 events.
- Windows Security validation: 2,439 events.
- Sysmon process creation validation: 526 events.
- Security Event IDs identified: 16.
- Six real failed authentication events observed.
- Synthetic positive threshold test: Passed.
- Synthetic negative threshold test: User-reported pass.
- Encoded PowerShell detection: Three matching events.
- System discovery detection: Three matching events.
- Nine SPL files created.

## Technical Challenges

Automatic field extraction was incomplete for XML Windows
events. Manual rex extraction recovered the required fields.

RUNAS password acquisition failed during authentication
testing. Windows lock-screen testing successfully generated
Event ID 4625 records.

## Validation Limitations

The brute-force threshold logic passed synthetic testing.
Real end-to-end positive threshold validation remains pending.

PowerShell and discovery negative controls remain pending.
Permanent automatic field extraction remains unresolved.

MITRE mappings describe detection behaviors and do not
establish confirmed malicious activity.

## Project Structure

- SPL/ - Detection rules and validation searches
- Notes/ - Technical documentation
- Screenshots/ - Practical evidence
- Evidence/ - Validation results

## References

- https://attack.mitre.org/techniques/T1110/
- https://attack.mitre.org/techniques/T1059/001/
- https://attack.mitre.org/techniques/T1082/
