# Day 11 – Windows Event Onboarding

## Objective
Configure and verify Windows Security and System event collection in Splunk and investigate successful and failed logon events.

## Lab Environment

| Component | Details |
|---|---|
| SIEM | Splunk Enterprise |
| Splunk Server | 192.168.170.135 |
| Index | soc_lab |
| Endpoint 1 | DESKTOP-BK0PE44 |
| Endpoint 2 | WIN-4H4NH1MFR6V |

## Event Sources

| Channel | Source | Sourcetype |
|---|---|---|
| Security | WinEventLog:Security | XmlWinEventLog:Security |
| System | WinEventLog:System | XmlWinEventLog:System |

## Windows Authentication Event IDs

- 4624 – Successful Logon
- 4625 – Failed Logon

## Monitoring Results

Last 7 days captured search:
- Total matching authentication events: 494
- Successful logons (4624): 490
- Failed logons (4625): 4

Controlled failed-logon test:
- Windows Security log recorded 2 fresh Event ID 4625 events.
- Splunk successfully received both events.
- Host: DESKTOP-BK0PE44.

## SPL Queries

1. security_events.spl
2. system_events.spl
3. login_monitoring.spl
4. failed_logon_investigation.spl

## Evidence

Screenshots are stored in the Screenshots folder.

## Skills Practiced

- Windows Security and System event monitoring
- Splunk Universal Forwarder log collection
- SPL search and event extraction
- Authentication monitoring
- Failed logon investigation
- Windows Audit Policy verification

## Status

Windows event onboarding and controlled failed-logon ingestion verified.
