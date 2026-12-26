# Day 20 - SOC Investigation Report

## Investigation Summary

Network activity was investigated using Sysmon Event IDs 1 and 3.

## Correlated Process

- Host: DESKTOP-BK0PE44
- Process: powershell.exe
- Parent: explorer.exe
- PID: 4564
- ProcessGuid: {5329e6ee-88b2-6b2f-9404-000000002100}
- Source IP: 192.168.170.1
- Destination IP: 192.168.170.135
- Destination ports: 8000 and 9997
- Protocol: TCP

## Timeline

- 09:28:18.640 UTC: PowerShell process creation
- 09:28:31.886 UTC: Network connection to port 8000
- Observed elapsed time: 13.246 seconds

## PID Reuse

PID 4564 was observed across four different process instances:

- powershell.exe
- auditpol.exe
- splunk-powershell.exe
- msedge.exe

Hostname and ProcessGuid provided a more reliable correlation key than PID alone.

## Additional Findings

System-generated UDP port 137 traffic to public destinations requires further investigation.

## Disposition

Controlled PowerShell connectivity test: expected lab activity.

Other observed network activity: not conclusively classified.

No confirmed malicious activity was established by this investigation.
