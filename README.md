# Splunk SOC Analyst Home Lab

**Progress: 22/30 core lab days (73.33%)** | [Latest practical: Day 22](Day-22/)

## Project Overview

A 30-Day hands-on Splunk SOC Analyst Home Lab designed to develop practical skills in SIEM administration, log management, endpoint monitoring, authentication analysis, configuration management, forwarder deployment, and security event investigation.

This project simulates a multi-platform SOC environment using Windows 11, Windows Server 2025, Ubuntu Server, Kali Linux, and Splunk Enterprise.

**Project Goal:** Build practical SOC Analyst L1/L2 skills through real-world SIEM configuration, log ingestion, troubleshooting, and security monitoring exercises.

## Lab Architecture

| Component | Purpose |
|---|---|
| Windows 11 | Endpoint monitoring and Windows event collection |
| Ubuntu Server 24.04 | Splunk Enterprise SIEM and Deployment Server |
| Kali Linux | Linux security testing and authentication log collection |
| Windows Server 2025 | Windows Server and Active Directory lab |
| VMware Workstation Pro | Virtualization |

## Lab Environment

| Configuration | Details |
|---|---|
| Splunk Enterprise | 10.6.2.5 |
| Splunk Universal Forwarder | 10.6.2.5 |
| Splunk Server IP | 192.168.170.135 |
| Splunk Web | http://192.168.170.135:8000 |
| Management / Deployment Port | 8089 |
| Receiving Port | 9997 |
| Main Index | soc_lab |

## Daily Lab Progress

### Day 01 — Splunk Enterprise Installation
- Installed Splunk Enterprise on Ubuntu Server.
- Configured Splunk Web.
- Created the `soc_lab` index.
- Verified initial lab connectivity.

### Day 02 — Multi-Source Log Ingestion
- Configured Ubuntu authentication and system logs.
- Enabled Splunk receiving port 9997.
- Installed Splunk Universal Forwarder on Windows 11.
- Collected Windows Security, System, and Application events.
- Verified Windows Event IDs 4624, 4625, and 4688.

### Day 03 — Windows Event Log Analysis
- Analyzed Windows Security, System, and Application logs.
- Investigated Windows authentication events.
- Explored Event IDs and important security fields.
- Practiced SPL searches for event analysis.

### Day 04 — Multi-Platform Log Onboarding
- Installed Universal Forwarder on Windows Server 2025.
- Integrated Kali Linux with Splunk.
- Configured Kali systemd journal log collection.
- Verified multi-platform event ingestion.

### Day 05 — Splunk Configuration Files and Precedence
- Explored Splunk configuration directories.
- Studied inputs.conf, outputs.conf, props.conf, transforms.conf, server.conf, and indexes.conf.
- Learned configuration precedence.
- Practiced configuration inspection using btool.
- Created configuration backups.

### Day 06 — Splunk Configuration Inspection
- Verified Splunk TCP receiving port 9997.
- Inspected the splunktcp://9997 input stanza.
- Used btool --debug to identify configuration sources.
- Inspected props.conf settings.
- Practiced Splunk configuration validation.

### Day 07 — Field Extraction and Authentication Analysis
- Analyzed Windows failed authentication events.
- Investigated Kali Linux authentication logs.
- Practiced SPL searches and field extraction.
- Compared authentication activity across platforms.
- Investigated failed logon activity and source IP information.

### Day 08 — Windows Universal Forwarder Configuration and Verification
- Verified Splunk Universal Forwarder 10.6.2.5 on Windows 11 and Windows Server 2025.
- Checked the SplunkForwarder service status and active forwarding destination.
- Reviewed inputs.conf for Windows Security, System, and Application Event Logs.
- Reviewed outputs.conf and confirmed forwarding to Splunk Enterprise at 192.168.170.135:9997.
- Tested TCP connectivity to the Splunk receiving port 9997.
- Verified Windows Server 2025 Security and System event ingestion in Splunk.
- Practiced SPL event ID extraction and event count analysis.
- Reviewed Event IDs 4799, 7036, and 1014.

### Day 09 — Splunk Deployment Server and Forwarder Management
- Enabled Splunk Deployment Server on Ubuntu Server.
- Configured Windows Universal Forwarder to communicate with the Deployment Server on port 8089.
- Verified deployment client phone-home connectivity.
- Created Server Class: Windows_Universal_Forwarders.
- Registered Windows 11 Universal Forwarder as a deployment client.
- Created a deployment application: Day09_Windows_App.
- Successfully deployed the application to the Windows Universal Forwarder.
- Inspected outputs.conf and used btool to verify effective receiver configuration.
- Created a backup of the original receiver configuration.
- Simulated an incorrect receiver destination using port 9998.
- Verified the incorrect receiver became inactive.
- Restored the correct receiver 192.168.170.135:9997.
- Confirmed successful forwarding recovery.

### Day 10 — Splunk Monitoring, Backup and Maintenance
- Enabled and reviewed Forwarder Monitoring in Splunk Monitoring Console.
- Monitored Universal Forwarder connectivity and outgoing data rate.
- Reviewed Splunk License Usage and ingestion statistics.
- Created Splunk configuration backup and verified archive integrity using SHA256.
- Checked Splunk Enterprise service status and running processes.
- Reviewed Ubuntu disk usage, memory utilization, CPU load, and system uptime.
- Investigated HEC-related log messages and verified HEC was disabled.
- Reviewed multi-host event ingestion using SPL.
- Troubleshot Kali Linux journal log collection.
- Verified recent Kali events and active forwarding connection to Splunk Receiver on port 9997.

### Day 11 — Windows Event Onboarding and Logon Monitoring
- Verified Windows Security and System event ingestion from Windows 11 and Windows Server 2025.
- Analyzed Windows authentication events using Event IDs 4624 (Successful Logon) and 4625 (Failed Logon).
- Reviewed logon audit policy using auditpol.
- Investigated authentication activity across both Windows endpoints.
- Performed a controlled failed-logon test on Windows 11.
- Generated and verified two fresh Event ID 4625 events in Windows Security logs and Splunk.
- Created SPL searches for Security events, System events, login monitoring, and failed-logon investigation.
- Documented investigation results and captured lab screenshots.

### Day 12 — Linux Log Onboarding
- Configured Linux log collection from Kali Linux.
- Forwarded Linux system and authentication logs to Splunk.
- Verified Linux event ingestion in the soc_lab index.
- Analyzed SSH authentication activity using SPL.
- Validated Linux host, source, sourcetype, and event counts.
- Documented Linux log onboarding and captured evidence.

### Day 13 — Sysmon Onboarding and Monitoring
- Installed and configured Sysmon 15.22 on Windows 11.
- Created a custom Sysmon XML configuration (schema 4.91).
- Enabled network connection and targeted registry monitoring.
- Configured Splunk Universal Forwarder to collect Sysmon Operational events.
- Verified Sysmon event ingestion in Splunk.
- Created SPL searches for process creation, network connections, registry activity, event distribution, and ingestion validation.
- Investigated Event ID 255 queue-overflow diagnostics and tuned the Sysmon configuration.
- Observed zero Event ID 255 events during the post-change 30-minute validation window.
- Captured screenshots and documented configuration and investigation evidence.

### Day 14 — PowerShell Script Block Logging and SOC Detection
- Configured Windows PowerShell Operational event collection through Splunk Universal Forwarder.
- Verified PowerShell Operational log ingestion into the `soc_lab` index.
- Analyzed PowerShell Event ID 4104 (Script Block Logging).
- Extracted and reviewed ScriptBlockText using SPL.
- Investigated PowerShell command execution activity.
- Performed suspicious keyword hunting for DownloadString, Invoke-Expression, EncodedCommand, FromBase64String, and Start-BitsTransfer.
- Executed a controlled detection test using `Write-Output "Day14-SOC-Detection-Test"`.
- Successfully located the controlled test event in Splunk.
- Created SPL searches for event distribution, Script Block analysis, suspicious keyword hunting, and controlled detection validation.
- Documented findings, configuration, and 30 evidence screenshots.

**Day-14 observation:** The selected suspicious keyword search returned zero matching events in the tested search window. This result does not establish that the endpoint is malware-free.

### Day 15 — SPL Statistics and Charts Practice
- Practiced SPL statistical commands: `stats`, `top`, and `rare`.
- Used statistical functions such as `count`, `dc()`, and `values()`.
- Applied `eval` and `case` for event classification.
- Created time-based event visualizations using `timechart`.
- Created host and sourcetype comparison charts using `chart`.
- Analyzed Windows Security Event ID 4625 (Failed Logon).
- Extracted account and source IP details using `rex`.
- Investigated two controlled failed logon attempts for the HACKER account.
- Verified event counts and host-wise log distribution.
- Captured screenshots and documented SPL queries and investigation findings.

**Day-15 observation:** Two Event ID 4625 events were identified for the HACKER account on DESKTOP-BK0PE44. The source IP was 127.0.0.1, indicating local logon activity in this test. No external attack or compromise was established.

### Day 16 — Parsing, Field Extraction and CIM

**Status: Completed**

#### Practical Activities

- Raw XML event and metadata inspection
- Field extraction using rex and spath
- Permanent field aliases and calculated fields
- Event line breaking verification
- props.conf and transforms.conf configuration
- Configuration precedence and btool troubleshooting
- Splunk CIM Add-on installation using CLI
- Permanent REPORT-based field extraction
- CIM network field normalization
- Event types and tags configuration
- Network Traffic data model validation using tstats
- Windows authentication monitoring (Event IDs 4624 and 4625)
- Failed-logon threshold detection and time-window aggregation
- Failure-to-success correlation using streamstats
- Interactive, Service and CachedInteractive logon classification

#### Practical Results

| Metric | Result |
|---|---|
| Event boundary sample | 1,000 events |
| Available CIM data models | 27 |
| Permanent extraction rules | 6 |
| CIM search event count | 13,035 |
| Final statistics rows | 20 |
| SPL practice queries | 13 |
| Configuration files | 4 |
| Interview questions | 16 |
| Evidence screenshots | 37 |

#### Skills Developed

Splunk Parsing, Regex, XML Field Extraction, CIM,
Data Normalization, Configuration Management,
Event Classification, Tags and Data Model Investigation.

#### Project Resources

- [SPL Queries](Day-16/SPL/)
- [Configuration Files](Day-16/Config/)
- [Result Notes](Day-16/Notes/Day16-Result-Note.md)
- [Interview Questions](Day-16/Notes/Day16-Interview-QA.md)
- [Practical Screenshots](Day-16/Screenshots/)

#### Limitations

Network Traffic data model validation was successful in
the current lab search context. Full CIM compliance,
global sharing, Endpoint mapping and data model
acceleration were not validated.

## Day 17 - Windows Authentication Monitoring

**Status:** Completed

### Practical Activities

- Windows Security Event ID 4624 and 4625 monitoring.
- Raw XML field extraction using rex.
- Successful and failed authentication investigation.
- Five-minute failed logon aggregation.
- Threshold-based detection engineering.
- Failed-to-successful authentication correlation.
- Interactive, Network, Service and CachedInteractive logon analysis.
- SOC investigation documentation and interview preparation.

### Key Results

| Metric | Result |
|---|---|
| Successful Logons | 208 |
| Failed Logons | 4 |
| Total Authentication Events | 212 |
| Overall Failure Rate | 1.89% |
| Interactive Failure Rate | 25% |
| Correlated Successful Logon | 1 |
| Last Failure to Success | 20.440 Seconds |
| Lab Severity | Medium |
| Potential MITRE ATT&CK | T1110.001 - Password Guessing |

### Skills Developed

Splunk SPL, Windows Security Logs, XML Field Extraction,
Authentication Monitoring, Detection Engineering,
Event Correlation, SOC Investigation and Incident Reporting.

### Project Resources

- [Day 17 Documentation](Day-17/README.md)
- [SPL Queries](Day-17/SPL/Day17-Authentication-Monitoring.spl)
- [Investigation Report](Day-17/Notes/Day17-Investigation-Report.md)
- [Interview Questions](Day-17/Notes/Day17-Interview-QA.md)
- [Evidence Screenshots](Day-17/Screenshots/)

### Investigation Outcome

Successfully detected four failed local interactive logons
followed by a successful authentication.

Detection validated. Account compromise is not confirmed.

## Day 18 - Brute Force and Password Spraying Detection

**Status:** Completed - 18 December 2026

### Practical Activities

- Windows authentication log analysis (4624 and 4625)
- Raw XML field extraction using SPL rex
- Brute force detection (One-to-One)
- Password spraying detection (One-to-Many)
- Distributed brute force detection (Many-to-One)
- Seven-day authentication baseline and threshold tuning
- False-positive analysis
- Scheduled Splunk alert configuration
- REST API and scheduler verification
- Positive synthetic alert firing
- Temporary alert cleanup

### Detection Results

| Detection | Result | Severity |
|---|---|---|
| Brute Force | 12 synthetic failures | Medium |
| Brute Force | 25 synthetic failures | High |
| Password Spraying | 6 unique synthetic users | High |
| Distributed Brute Force | 6 sources and 12 synthetic failures | High |

### Key Achievements

- Analyzed 14 failed logons across seven days.
- Established initial authentication detection thresholds.
- Configured automated brute force monitoring every five minutes.
- Verified successful scheduler execution.
- Confirmed positive synthetic alert firing.
- Disabled temporary test alert using Splunk REST API.
- Documented 9 SPL searches and 23 evidence screenshots.
- Prepared an incident response playbook and 20 interview Q&As.

### MITRE ATT&CK

- T1110 - Brute Force
- T1110.001 - Password Guessing
- T1110.003 - Password Spraying

### Final Alert Status

- SOC Windows Brute Force Detection: Enabled
- Temporary Synthetic Test Alert: Disabled

### Limitations

Positive detection tests used synthetic telemetry.
Thresholds remain provisional lab settings.
Positive end-to-end firing of the original Windows alert
has not been independently verified.

### Project Resources

- [Day 18 Documentation](Day-18/README.md)
- [SPL Detection Queries](Day-18/SPL/)
- [Alert Configuration](Day-18/Config/Alert-Configuration.md)
- [Practical Result Note](Day-18/Notes/Day18-Result-Note.md)
- [Incident Response Playbook](Day-18/Notes/Incident-Response-Playbook.md)
- [Interview Questions and Answers](Day-18/Notes/Interview-QA.md)
- [Evidence Screenshots](Day-18/Screenshots/)

## Day 19 — PowerShell & Process Detection

**Status:** Completed — 20 December 2026

### Activities Performed
- PowerShell Operational log monitoring.
- Script Block Logging (Event ID 4104) verification.
- Windows Security process creation (Event ID 4688) monitoring.
- Sysmon process creation (Event ID 1) analysis.
- Raw XML field extraction using SPL.
- Encoded PowerShell command detection.
- Suspicious parent-child process relationship hunting.
- Multi-source process correlation using normalized PIDs.
- SOC investigation and incident classification.

### Detection Results

| Metric | Result |
|---|---:|
| PowerShell 4104 Events | 297 |
| Security 4688 Events | 2,763 |
| Sysmon Process Events | 2,480 |
| Exported Process Records | 364 |
| Filtered Detection Records | 16 |
| Fully Correlated Processes | 3 |
| SPL Queries | 9 |
| Evidence Screenshots | 16 |

### MITRE ATT&CK Coverage
- T1059.001 — PowerShell
- T1059.003 — Windows Command Shell
- T1027 — Obfuscated Files or Information

### Key Achievement
Successfully correlated Sysmon Event ID 1, Windows Security Event ID 4688, and PowerShell Event ID 4104 to validate encoded PowerShell execution and parent-child process relationships.

All tests were performed using benign markers in an authorized lab environment.

Counts reflect separate search snapshots. The final correlation identified three authorized test processes: one encoded-command execution and two parent-child tests.

### Limitations

Encoded commands and unusual parent processes are investigation indicators, not proof of compromise. Production correlation requires bounded time windows and process identity checks to account for PID reuse.

### Project Resources

- [Day 19 Documentation](Day-19/README.md)
- [SPL Detection Queries](Day-19/SPL/)
- [Result Note](Day-19/Notes/Day19-Result-Note.md)
- [Investigation Report](Day-19/Notes/Investigation-Report.md)
- [Detection Logic](Day-19/Notes/Detection-Logic.md)
- [Interview Q&A](Day-19/Notes/Interview-QA.md)
- [Evidence Screenshots](Day-19/Screenshots/)
- [CSV Evidence](Day-19/Evidence/)

## Day 20 — Network Activity & Correlation

**Status:** Core Lab Completed — 26 December 2026

### Practical Activities

- Analyzed Sysmon Event IDs 1 and 3 using search-time XML field extraction.
- Correlated process creation and network connections using hostname and ProcessGuid.
- Validated controlled Windows and Kali Linux connectivity tests.
- Identified PID reuse and investigated unmatched process creation records.
- Validated six dashboard searches for outbound events, destination IPs, ports, processes, protocols and activity over time.
- Reviewed Linux journal and syslog network-related records.

### Key Results

| Metric | Result |
|---|---:|
| Latest outbound event search | 14,684 |
| TCP events | 4,868 |
| UDP events | 9,772 |
| Unmatched ProcessGuid groups | 40 |
| Linux network-related keyword matches | 290 |
| SPL queries | 13 |
| Evidence screenshots | 30 |
| Markdown documents | 6 |

Counts reflect separate search snapshots, not a synchronized dataset.

### Investigation Outcome

Validated PowerShell process-to-network correlation for controlled TCP connections to the lab Splunk server. PID reuse demonstrated why hostname and ProcessGuid are preferable to PID alone. No confirmed compromise was established.

### Limitations

Combined dashboard deployment, CSV exports and bucket health investigation remain pending. Linux keyword matches do not establish complete per-process network visibility. A missing event is not proof that activity did not occur.

### Project Resources

- [Day 20 Documentation](Day-20/README.md)
- [SPL Queries](Day-20/SPL/)
- [Result Note](Day-20/Notes/Day20-Result-Note.md)
- [Investigation Report](Day-20/Notes/Investigation-Report.md)
- [Interview Q&A](Day-20/Notes/Interview-QA.md)
- [Data Gaps and Limitations](Day-20/Notes/Data-Gaps-and-Limitations.md)
- [Evidence Screenshots](Day-20/Screenshots/)

## Day 21 - Alerting & SOC Triage

**Status:** Core Lab Completed - 26 December 2026

### Practical Activities

- Validated Windows Security Event ID 4625.
- Resolved missing event fields using raw XML extraction.
- Configured scheduled Windows authentication alerts.
- Implemented a five-minute detection window.
- Configured ten-minute alert throttling.
- Verified saved search configuration using REST API.
- Validated scheduler execution and live alert firing.
- Correlated failed logins followed by successful authentication.
- Verified private alert visibility using a non-admin account.
- Developed a SOC triage and incident investigation playbook.

### Key Results

| Metric | Result |
|---|---:|
| Scheduler executions observed | 7 |
| Successful executions | 7 |
| Observed execution success rate | 100% |
| Triggered alerts | 2 |
| Failed-login threshold | 3 |
| Detection window | 5 minutes |
| Throttle configuration | 10 minutes |
| Failure-to-success correlations | 1 |
| Prior failed logins | 4 |
| SPL queries | 9 |
| Markdown documents | 6 |
| Evidence screenshots | 27 |
| CSV evidence files | 2 |
| Total project files | 44 |

### Alert Configuration

| Setting | Value |
|---|---|
| Alert | SOC - Multiple Failed Login Attempts |
| Cron | */5 * * * * |
| Earliest | -5m@m |
| Latest | @m |
| Threshold | 3 failed attempts |
| Severity | Medium |
| Trigger mode | Once (Digest) |
| Suppression period | 10 minutes |
| Action | Add to Triggered Alerts |

### Investigation Outcome

Successfully validated a scheduled Windows authentication
alert using a five-minute detection window.

Four failed local interactive logons were followed by
successful authentication within the correlation window.

The last failure-to-success interval was 14.525 seconds.

The source IP was a loopback address. Account compromise
was not established.

### MITRE ATT&CK Candidate Mapping

- T1110 - Brute Force
- T1110.001 - Password Guessing

### Skills Developed

Scheduled Alerting, Detection Engineering, SPL,
REST API Verification, Authentication Correlation,
SOC Triage, RBAC and Incident Documentation.

### Limitations

- Actual duplicate suppression behavior remains unverified.
- Email notification was not tested.
- Threshold 3 was retained for the validated lab rule.
- Proposed threshold 5 was not tested.
- RBAC testing used the default non-admin user role.
- Custom SOC Analyst role testing remains pending.

### Project Resources

- [Day 21 Documentation](Day-21/README.md)
- [SPL Detection Queries](Day-21/SPL/)
- [Alert Configuration](Day-21/Notes/Alert-Configuration.md)
- [SOC Triage Playbook](Day-21/Notes/SOC-Triage-Playbook.md)
- [Incident Report](Day-21/Notes/Incident-Report.md)
- [Interview Q&A](Day-21/Notes/Interview-QA.md)
- [Result Note](Day-21/Notes/Day21-Result-Note.md)
- [Evidence Screenshots](Day-21/Screenshots/)
- [CSV Evidence](Day-21/Evidence/)

## Day 22 - Detection Engineering & MITRE ATT&CK

**Status:** Core Lab Completed - 01 January 2027 (Validation Limitations Documented)

### Practical Activities

- Developed three SPL-based detections using Windows Security and Sysmon telemetry.
- Recovered missing XML fields using search-time `rex` extraction.
- Verified Windows failed-logon auditing and account lockout policy.
- Matched newly generated Windows Event Record IDs in Splunk to verify forwarding.
- Tested fixed five-minute authentication buckets and synthetic threshold logic.
- Validated encoded PowerShell and system discovery process creation detections.
- Documented prerequisites, false positives, blind spots, tuning and severity rationale.

### Detection Coverage

| Detection ID | Behavior | MITRE ATT&CK | Tactic | Severity | Validation |
|---|---|---|---|---|---|
| DET-022-01 | Potential Brute Force | T1110 (Candidate) | Credential Access | Medium | Real below-threshold and synthetic positive tests passed |
| DET-022-02 | Encoded PowerShell | T1059.001 | Execution | Medium | Positive telemetry test passed |
| DET-022-03 | System Information Discovery | T1082 | Discovery | Low | Positive telemetry test passed |

### Key Results

| Metric | Result |
|---|---:|
| Real failed authentication events observed | 6 |
| Real failed-logon bucket counts | 4 and 2 |
| Synthetic positive threshold | 5 events; 1 result |
| Synthetic negative threshold | 4 events; 0 results (user-reported) |
| Encoded PowerShell matching events | 3 |
| System discovery matching events | 3 |
| Detection rules | 3 |
| Supporting validation queries | 4 |
| Synthetic unit tests | 2 |
| Total SPL files | 9 |
| Markdown documents | 7 |
| Evidence screenshots | 15 |
| Total Day 22 files | 31 |

### Investigation Outcome

Real failed authentication events were observed in two separate five-minute buckets, neither reaching the threshold of five. Synthetic testing validated the aggregation and threshold logic. Newly generated Windows Event Record IDs 394149 and 394150 were matched in Splunk.

Sysmon telemetry identified three encoded PowerShell events and three system discovery events (two hostname.exe executions and one systeminfo.exe execution). Controlled lab activity supports behavior-based mapping, not a finding of malicious intent or compromise.

### Skills Developed

Detection Engineering, SPL, XML Field Extraction, MITRE ATT&CK Mapping, Synthetic Unit Testing, Threshold Analysis, Detection Tuning and Coverage Assessment.

### Limitations

- Real end-to-end positive brute-force threshold testing remains pending; T1110 is a candidate mapping.
- The synthetic negative result was reported by the lab operator.
- PowerShell and discovery negative controls remain pending.
- Permanent automatic XML field extraction remains unresolved for the affected events.
- Fixed time buckets can miss attempts spanning adjacent intervals.
- Three selected techniques do not establish comprehensive MITRE ATT&CK coverage.

### Project Resources

- [Day 22 Documentation](Day-22/README.md)
- [SPL Detection Queries](Day-22/SPL/)
- [Detection Engineering Notes](Day-22/Notes/Detection_Engineering.md)
- [Detection Rules](Day-22/Notes/Detection_Rules.md)
- [MITRE ATT&CK Mapping](Day-22/Notes/MITRE_ATTCK_Mapping.md)
- [Coverage and Blind Spots](Day-22/Notes/Coverage_and_Blind_Spots.md)
- [Interview Q&A](Day-22/Notes/Interview_QA.md)
- [Validation Results](Day-22/Evidence/Validation_Results.md)
- [Evidence Screenshots](Day-22/Screenshots/)

## Repository Structure

```text
Splunk-SOC-Analyst-Lab/
|-- Day-01/
|-- Day-02/
|-- Day-03/
|-- Day-04/
|-- Day-05/
|-- Day-06/
|-- Day-07/
|-- Day-08/
|-- Day-09/
|-- Day-10/
|-- Day-11/
|-- Day-12/
|-- Day-13/
|   |-- README.md
|   |-- SPL/
|   `-- Screenshots/
|-- Day-14/
|   |-- README.md
|   |-- Config/
|   |-- SPL/
|   `-- Evidence/
|-- Day-15/
|   |-- Notes/
|   |-- Screenshots/
|   `-- SPL/
|-- Day-16/
|   |-- Config/
|   |-- Notes/
|   |-- Screenshots/
|   `-- SPL/
|-- Day-17/
|   |-- README.md
|   |-- Notes/
|   |-- Screenshots/
|   `-- SPL/
|-- Day-18/
|   |-- README.md
|   |-- Config/
|   |-- Notes/
|   |-- Screenshots/
|   `-- SPL/
|-- Day-19/
|   |-- README.md
|   |-- Notes/
|   |-- SPL/
|   |-- Screenshots/
|   `-- Evidence/
|-- Day-20/
|   |-- README.md
|   |-- Notes/
|   |-- SPL/
|   `-- Screenshots/
|-- Day-21/
|   |-- README.md
|   |-- Notes/
|   |-- SPL/
|   |-- Screenshots/
|   `-- Evidence/
|-- Day-22/
|   |-- README.md
|   |-- Evidence/
|   |-- Notes/
|   |-- Screenshots/
|   `-- SPL/
|-- Documentation/
|-- Screenshots/
`-- README.md
```

Each daily folder contains practical documentation, configuration files, SPL queries, and screenshot evidence of the lab exercises where applicable.

## Tools and Technologies

- Splunk Enterprise
- Splunk Universal Forwarder
- Splunk Deployment Server
- Search Processing Language (SPL)
- Ubuntu Server 24.04
- Windows 11
- Windows Server 2025
- Kali Linux
- VMware Workstation Pro
- Linux systemd journal
- Windows Event Logs
- PowerShell
- Sysmon
- Splunk Common Information Model (CIM)
- Regular expressions and XML field extraction
- Git and GitHub
- MITRE ATT&CK

## Key Learning Outcomes

- SIEM installation and administration
- Universal Forwarder deployment and verification
- Multi-source log ingestion
- Splunk configuration management and precedence
- Configuration troubleshooting using btool
- Windows and Linux event analysis
- Authentication and failed-logon monitoring
- SPL-based security investigations
- Deployment Server and Server Class management
- Deployment app creation and distribution
- Forwarder connectivity troubleshooting
- Receiver failure simulation and recovery
- Backup verification and system health monitoring
- Sysmon onboarding and endpoint activity monitoring
- PowerShell Script Block Logging and Event ID 4104 analysis
- Suspicious PowerShell keyword hunting
- Controlled SOC detection testing
- SPL statistics and time-based visualizations
- Search-time field extraction using EXTRACT and REPORT
- Field aliases, calculated fields and event boundary checks
- CIM network field normalization, event types and tags
- Network Traffic data model validation using tstats
- Brute-force and password-spraying detection and threshold tuning
- Encoded PowerShell and parent-child process detection
- Multi-source process correlation across Sysmon, Security and PowerShell logs

- ProcessGuid-based network correlation and PID reuse investigation
- Outbound network monitoring and telemetry gap analysis

- Scheduled Windows authentication alerting
- REST API and scheduler execution verification
- Failure-to-success authentication correlation
- SOC alert triage and private alert access verification
- Behavior-based detection engineering and MITRE ATT&CK mapping
- Synthetic positive and negative threshold testing
- Detection severity, prerequisites, tuning and coverage gap analysis

## Project Status

| Day | Topic | Status |
|---|---|---|
| [Day 01](Day-01/) | Splunk Enterprise Installation | Completed |
| [Day 02](Day-02/) | Multi-Source Log Ingestion | Completed |
| [Day 03](Day-03/) | Windows Event Log Analysis | Completed |
| [Day 04](Day-04/) | Multi-Platform Log Onboarding | Completed |
| [Day 05](Day-05/) | Configuration Files and Precedence | Completed |
| [Day 06](Day-06/) | Configuration Inspection | Completed |
| [Day 07](Day-07/) | Field Extraction and Authentication Analysis | Completed |
| [Day 08](Day-08/) | Universal Forwarder Configuration | Completed |
| [Day 09](Day-09/) | Deployment Server and Forwarder Management | Completed |
| [Day 10](Day-10/) | Monitoring, Backup and Maintenance | Completed |
| [Day 11](Day-11/) | Windows Event Onboarding and Logon Monitoring | Completed |
| [Day 12](Day-12/) | Linux Log Onboarding | Completed |
| [Day 13](Day-13/) | Sysmon Onboarding and Monitoring | Completed |
| [Day 14](Day-14/) | PowerShell Script Block Logging and SOC Detection | Completed |
| [Day 15](Day-15/) | SPL Statistics and Charts Practice | Completed |
| [Day 16](Day-16/) | Parsing, Field Extraction and CIM | Completed |
| [Day 17](Day-17/) | Windows Authentication Monitoring | Completed |
| [Day 18](Day-18/) | Brute Force and Password Spraying Detection | Completed |
| [Day 19](Day-19/) | PowerShell & Process Detection | Completed |
| [Day 20](Day-20/) | Network Activity & Correlation | Core Lab Completed |
| [Day 21](Day-21/) | Alerting & SOC Triage | Core Lab Completed |
| [Day 22](Day-22/) | Detection Engineering & MITRE ATT&CK | Core Lab Completed (Validation Limitations Documented) |
| Day 23-30 | Upcoming SOC Lab Exercises | Planned |

**Current Progress: 22/30 core lab days (73.33%)**

![Progress](https://img.shields.io/badge/Progress-73.33%25-brightgreen)
![Completed](https://img.shields.io/badge/Core%20Labs-22%2F30-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

**Latest Practical:** Day 22 - Detection Engineering & MITRE ATT&CK

**Last Updated:** 01 January 2027

## Author

**Sourabh Kumar Saw**

Cyber Security Analyst | SOC Analyst | VAPT

GitHub: https://github.com/sourabh7078

Project Repository: https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab

This is an ongoing hands-on learning project. New configurations, investigations, documentation, and practical evidence will be added daily.

## About

30-Day Splunk SOC Analyst Home Lab | SIEM | Windows Event Logs | Linux Log Monitoring | Sysmon | PowerShell | CIM | Authentication Monitoring | Threat Detection

