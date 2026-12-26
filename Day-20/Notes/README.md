# Day 20 - Network Activity and Correlation

## Objective

Analyze Windows and Linux network telemetry using Splunk Enterprise and correlate process creation with network connections.

## Tools and Technologies

- Splunk Enterprise
- Sysmon
- Windows PowerShell
- Kali Linux
- Ubuntu
- Splunk Universal Forwarder
- SPL and XML field extraction

## Activities

- Sysmon Event ID 3 network monitoring
- Sysmon Event ID 1 process creation analysis
- ProcessGuid-based correlation
- Controlled Windows and Linux connectivity testing
- Outbound network activity analysis
- Destination IP and port analysis
- Network protocol distribution
- Linux journal and syslog analysis
- Telemetry gap identification

## Key Results

- 14,684 outbound events in the latest process search
- 4,868 TCP and 9,772 UDP events in the protocol search
- 40 unmatched process GUID groups
- 290 Linux network-related keyword matches
- 30 evidence screenshots
- Six dashboard searches validated

## Status

Network analysis and Windows process correlation validated.
Combined dashboard deployment and CSV exports remain pending.

## Limitations

Searches were executed at different times. Rawdata read errors and incomplete Linux connection-level visibility may affect results.
