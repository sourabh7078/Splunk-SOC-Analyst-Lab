# Day 13 – Sysmon Onboarding and Event Monitoring

## Objective
Deploy Microsoft Sysmon on a Windows endpoint, configure targeted registry and network monitoring, and forward Sysmon telemetry to Splunk Enterprise for SOC investigation.

## Lab Environment

| Component | Details |
|---|---|
| SIEM | Splunk Enterprise |
| Splunk Server | Ubuntu Server |
| Splunk IP | 192.168.170.135 |
| Index | soc_lab |
| Endpoint | Windows 11 |
| Hostname | DESKTOP-BK0PE44 |
| Sysmon Version | 15.22 |
| Configuration Schema | 4.91 |
| Sysmon Log Channel | Microsoft-Windows-Sysmon/Operational |

## Tasks Completed

- Installed and configured Sysmon 15.22.
- Created custom Sysmon XML configuration.
- Enabled NetworkConnect monitoring.
- Configured targeted RegistryEvent monitoring for Run and RunOnce locations.
- Removed broad Services registry monitoring to reduce unnecessary event volume.
- Configured Splunk Universal Forwarder to collect Sysmon Operational events.
- Verified Sysmon events in Splunk.
- Investigated Event ID 255 driver queue overflow events.
- Tuned Sysmon configuration and performed post-change validation.

## Monitored Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process Creation |
| 3 | Network Connection |
| 5 | Process Termination |
| 12 | Registry Object Create/Delete |
| 13 | Registry Value Set |
| 16 | Sysmon Configuration Change |
| 255 | Sysmon Error / Diagnostic Event |

## Splunk Validation Results

### Event Distribution
Latest 15-minute validation:

| Event ID | Count |
|---|---:|
| 3 | 489 |
| 5 | 224 |
| 1 | 220 |
| 12 | 143 |
| 13 | 84 |
| 16 | 1 |
| Total | 1161 |

### Queue Health
- Historical Event ID 255 events were identified.
- Sysmon configuration was tuned to remove broad Services registry monitoring.
- Post-change 30-minute validation returned 0 Event ID 255 events.
- This confirms no queue overflow diagnostic events were observed in that tested window. Continued monitoring is recommended.

## Configuration

Active configuration:
`Config/network-registry-monitor.xml`

Original configuration backup:
`Config/network-registry-monitor-original.xml`

## SPL Queries

The `SPL` directory contains queries for:
- Sysmon ingestion validation
- Event ID distribution
- Process creation monitoring
- Network connection monitoring
- Registry monitoring
- Driver queue health

## Repository Structure

```text
Day-13/
├── Config/
│   ├── network-registry-monitor.xml
│   └── network-registry-monitor-original.xml
├── Evidence/
└── SPL/
    ├── network_connection_monitoring.spl
    ├── process_creation_monitoring.spl
    ├── registry_monitoring.spl
    ├── sysmon_event_distribution.spl
    ├── sysmon_ingestion_validation.spl
    └── sysmon_queue_health.spl
```

## Skills Practiced

- Windows Endpoint Monitoring
- Sysmon Configuration
- Windows Event Logging
- Splunk Universal Forwarder
- SIEM Log Ingestion
- SPL Search and Investigation
- Registry Monitoring
- Network Connection Monitoring
- Troubleshooting Event Queue Overflow

## Outcome

Successfully onboarded Sysmon telemetry from a Windows 11 endpoint into Splunk Enterprise and validated process, network, registry, and configuration events.

