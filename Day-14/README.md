@'

\# Day 14 - PowerShell Script Block Logging \& SOC Detection



\## Objective

Configure PowerShell Operational event collection through Splunk Universal Forwarder and investigate PowerShell Script Block Logging events.



\## Lab Environment

\- SIEM: Splunk Enterprise 10.6.2.5

\- Endpoint: Windows 11

\- Host: DESKTOP-BK0PE44

\- Index: soc\_lab

\- Data Source: WinEventLog:Microsoft-Windows-PowerShell/Operational

\- Event ID: 4104

\- Forwarder: Splunk Universal Forwarder 10.6.2.5



\## Tasks Completed

1\. Enabled PowerShell Operational log collection.

2\. Configured Splunk Universal Forwarder inputs.conf.

3\. Verified Event ID 4104 ingestion in Splunk.

4\. Extracted ScriptBlockText for investigation.

5\. Analysed PowerShell command execution activity.

6\. Performed suspicious keyword hunting.

7\. Executed a controlled PowerShell detection test.

8\. Captured screenshots as lab evidence.



\## Event Ingestion Validation

Observed event counts during validation:

\- Event ID 4104: 44

\- Event ID 40961: 4

\- Event ID 40962: 4

\- Event ID 53504: 4



Counts represent one point-in-time search result and may change.



\## Script Block Analysis

Extracted PowerShell ScriptBlockText using SPL rex and reviewed commands including:

\- Get-Service SplunkForwarder

\- Restart-Service SplunkForwarder

\- Splunk btool inputs list --debug

\- Get-Content inputs.conf



\## Suspicious Keyword Hunting

Searched for selected keywords:

\- DownloadString

\- Invoke-Expression

\- EncodedCommand

\- FromBase64String

\- Start-BitsTransfer



Result: 0 matching events in the tested search window. This does not establish that the endpoint is malware-free.



\## Controlled Detection Test

Executed:

```powershell

Write-Output "Day14-SOC-Detection-Test"

