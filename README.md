# Splunk SOC Analyst Home Lab

## Project Overview

A 30-Day hands-on Splunk SOC Analyst Home Lab focused on SIEM administration, multi-source log ingestion, configuration management, security monitoring, authentication analysis, and threat detection.

The project simulates a multi-platform SOC environment using Windows, Ubuntu Server, Kali Linux, and Splunk Enterprise.

## Lab Architecture

| Component | Purpose |
|---|---|
| Windows 11 | Endpoint monitoring and Windows event collection |
| Ubuntu Server 24.04 | Splunk Enterprise SIEM |
| Kali Linux | Linux security testing and authentication log collection |
| Windows Server 2025 | Windows Server and Active Directory lab |
| VMware Workstation Pro | Virtualization |

## Lab Environment

- Splunk Enterprise: 10.6.2.5
- Splunk Universal Forwarder: 10.6.2.5
- Splunk Server IP: `192.168.170.135`
- Splunk Web: `http://192.168.170.135:8000`
- Receiving Port: `9997`
- Main Index: `soc_lab`

## Daily Lab Progress

### Day 01 – Splunk Enterprise Installation
- Installed Splunk Enterprise on Ubuntu Server.
- Configured Splunk Web.
- Created the `soc_lab` index.
- Verified initial lab connectivity.

### Day 02 – Multi-Source Log Ingestion
- Configured Ubuntu authentication and system logs.
- Enabled Splunk receiving port 9997.
- Installed Splunk Universal Forwarder on Windows 11.
- Collected Windows Security, System, and Application events.
- Verified Windows Event IDs:
  - 4624 – Successful Logon
  - 4625 – Failed Logon
  - 4688 – Process Creation

### Day 03 – Windows Event Log Analysis
- Analyzed Windows Security, System, and Application logs.
- Investigated Windows authentication events.
- Explored Event IDs and important security fields.
- Practiced SPL searches for event analysis.

### Day 04 – Multi-Platform Log Onboarding
- Installed Universal Forwarder on Windows Server 2025.
- Integrated Kali Linux with Splunk.
- Configured Kali systemd journal log collection.
- Verified multi-platform event ingestion.

### Day 05 – Splunk Configuration Files and Precedence
- Explored Splunk configuration directories.
- Studied `inputs.conf`, `outputs.conf`, `props.conf`, `transforms.conf`, `server.conf`, and `indexes.conf`.
- Learned configuration precedence.
- Practiced configuration inspection using `btool`.
- Created a configuration backup.

### Day 06 – Splunk Configuration Inspection
- Verified Splunk TCP receiving port 9997.
- Inspected the `splunktcp://9997` input stanza.
- Used `btool --debug` to identify configuration sources.
- Inspected `props.conf` settings.
- Practiced Splunk configuration validation.

### Day 07 – Field Extraction and Authentication Analysis
- Analyzed Windows failed authentication events.
- Investigated Kali Linux authentication logs.
- Practiced SPL searches and field extraction.
- Compared authentication activity across platforms.
- Investigated failed logon activity and source IP information.

### Day 08 – Windows Universal Forwarder Configuration and Verification
- Verified Splunk Universal Forwarder 10.6.2.5 on Windows 11 and Windows Server 2025.
- Checked the `SplunkForwarder` service status and active forwarding destination.
- Reviewed `inputs.conf` for Windows Security, System, and Application Event Logs.
- Reviewed `outputs.conf` and confirmed forwarding to Splunk Enterprise at `192.168.170.135:9997`.
- Tested TCP connectivity to the Splunk receiving port 9997.
- Verified Windows Server 2025 Security and System event ingestion in Splunk.
- Practiced SPL event ID extraction and event count analysis.
- Reviewed Event IDs 4799, 7036, and 1014 without treating individual events as proof of malicious activity.

## Repository Structure

```text
Splunk-SOC-Analyst-Lab/
│
├── Day-01/
├── Day-02/
├── Day-03/
├── Day-04/
├── Day-05/
├── Day-06/
├── Day-07/
├── Day-08/
│   ├── Day-08-Universal-Forwarder-Windows.md
│   └── Screenshot*.png
├── Documentation/
├── Screenshots/
└── README.md
```

Each daily folder contains practical evidence and its documentation where available.

## Tools and Technologies

- Splunk Enterprise
- Splunk Universal Forwarder
- Search Processing Language (SPL)
- Ubuntu Server 24.04
- Windows 11
- Windows Server 2025
- Kali Linux
- VMware Workstation Pro
- Linux systemd journal
- Windows Event Logs
- PowerShell

## Key Learning Outcomes

- SIEM installation and administration
- Universal Forwarder deployment and verification
- Multi-source log ingestion
- Splunk configuration management
- Configuration troubleshooting using btool
- Windows and Linux event analysis
- Authentication monitoring
- SPL-based security investigations
- Basic Windows endpoint log investigation

## Project Status

| Day | Status |
|---|---|
| Day 01 | Completed |
| Day 02 | Completed |
| Day 03 | Completed |
| Day 04 | Completed |
| Day 05 | Completed |
| Day 06 | Completed |
| Day 07 | Completed |
| Day 08 | Completed |
| Day 09–30 | Planned |

**Current Progress: 9/30 Days (29.7%)**

---

## Author

**Sourabh Kumar Saw**

Cyber Security Analyst | SOC Analyst | VAPT

GitHub: https://github.com/sourabh7078

Project Repository: https://github.com/sourabh7078/Splunk-SOC-Analyst-Lab
