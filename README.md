

\# Splunk SOC Analyst Home Lab



\## Project Overview

A 30-Day hands-on Splunk SOC Analyst Home Lab focused on SIEM monitoring, log ingestion, security event analysis, and threat detection.



\## Lab Architecture

\- Windows 11 – Endpoint monitoring

\- Ubuntu Server 24.04 – Splunk Enterprise SIEM

\- Kali Linux – Security testing

\- Windows Server 2025 – Active Directory and Windows Server lab

\- VMware Workstation – Virtualization



\## Day 1 – Splunk Installation

\- Installed Splunk Enterprise on Ubuntu Server.

\- Configured Splunk Web.

\- Created `soc\_lab` index.

\- Verified initial lab connectivity.



\## Day 2 – Multi-Source Log Ingestion

\- Configured Ubuntu authentication logs (`auth.log`).

\- Configured Ubuntu system logs (`syslog`).

\- Enabled Splunk receiving port 9997.

\- Installed Splunk Universal Forwarder on Windows 11.

\- Collected Security, System and Application events.

\- Verified Windows Event IDs:

&#x20; - 4624 – Successful Logon

&#x20; - 4625 – Failed Logon

&#x20; - 4688 – Process Creation



\## Repository Structure

```text

Splunk-SOC-Analyst-Lab/

├── Day-01/

├── Day-02/

├── Documentation/

├── Screenshots/

└── README.md

```



\## Tools

\- Splunk Enterprise 10.6.2

\- Splunk Universal Forwarder

\- Ubuntu Server 24.04

\- Windows 11

\- Kali Linux

\- Windows Server 2025

\- VMware Workstation Pro



\## Project Status

\- Day 1: Completed

\- Day 2: Completed

\- Day 3–30: Planned





