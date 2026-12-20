# SOC Investigation Report

## Incident Title
Suspicious PowerShell and Process Execution Detection

## Incident Details
- Incident ID: SOC-LAB-DAY19-001
- Date: 20 December 2026
- Initial Priority: Medium
- Final Classification: Authorized Benign Activity
- Status: Closed - Lab Validation
- Host: DESKTOP-BK0PE44

## Detection Summary
Splunk identified encoded PowerShell execution and
cmd.exe spawning powershell.exe.

## Evidence Sources
- Sysmon Event ID 1
- Windows Security Event ID 4688
- PowerShell Event ID 4104

## Investigation Timeline (UTC)

| Time | Activity |
|---|---|
| 14:30:06.305 | Encoded command preparation |
| 14:30:06.324 | Encoded process correlation begins |
| 14:30:06.357 | Sysmon process creation |
| 14:30:06.688 | Decoded script block captured |
| 14:32:42.547 | First parent-child correlation begins |
| 14:32:43.341 | First correlation ends |
| 14:33:22.666 | Security 4688 process creation |
| 14:33:22.741 | Sysmon process creation |
| 14:33:23.881 | PowerShell script block captured |

## Investigation Findings
- Three PowerShell processes were correlated.
- Process IDs and timestamps supported the correlation.
- Encoded content contained a harmless test marker.
- Parent-child execution printed a benign test marker.
- No harmful payload was used.

## MITRE ATT&CK Detection Coverage
- T1059.001 - PowerShell
- T1059.003 - Windows Command Shell
- T1027 - Obfuscated Files or Information

## Recommended Production Investigation
- Verify executing user and privileges.
- Review process hashes and digital signatures.
- Inspect parent and child process relationships.
- Review associated network connections.
- Check endpoint security alerts.
- Validate business justification.

## Final Disposition
Authorized benign detection test.
No containment required for the observed lab activity.

## Limitations
PID reuse must be considered in production.
Use ProcessGuid, process start time and bounded
correlation windows wherever possible.
Network and file activity were not independently
investigated during this test.
