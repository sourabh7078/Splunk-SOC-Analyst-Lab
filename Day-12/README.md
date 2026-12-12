:::writing{variant="document" id="61213"}

\# Day 12 – Linux Log Onboarding and Authentication Monitoring



\## Objective

Onboard Kali Linux journal logs into Splunk Enterprise and investigate Linux SSH authentication and sudo activities.



\## Lab Environment

\- SIEM: Splunk Enterprise 10.6.2.5

\- Endpoint: Kali Linux

\- Endpoint IP: 192.168.170.129

\- Universal Forwarder: 10.6.2.5

\- Index: `soc\_lab`



\## Log Collection

\- Log file: `/var/log/kali-journal.log`

\- Host: `kali`

\- Sourcetype: `kali:journal`

\- Collection: systemd journal export

\- Service: `kali-journal-export.service`



\## Ingestion Validation

\- Events received in last 24 hours: 12,378

\- Recent events verified: 241

\- SSH-related events: 5

\- Successful SSH authentication events: 1

\- Sudo command events: 23



\## Security Monitoring

1\. Linux journal log ingestion.

2\. SSH authentication monitoring.

3\. Successful SSH login investigation.

4\. Sudo command activity monitoring.

5\. PAM session activity investigation.



\## Key Findings

\- Linux journal events successfully reached Splunk.

\- Host, source, sourcetype and index were validated.

\- Successful SSH password authentication was identified for user `kali`.

\- Sudo command execution activity was visible in Splunk.

\- Raw event timestamps included the `+05:30` timezone.



\## Interview Question



\*\*How would you onboard and validate Linux authentication logs?\*\*



I would configure a Splunk Universal Forwarder or an appropriate log collection method on the Linux endpoint. I would collect authentication logs such as `/var/log/auth.log` where available, or systemd journal events on systems using journald. I would configure the correct index and sourcetype, validate ingestion, and check host, source, timestamps and event counts in Splunk. Finally, I would investigate SSH login success/failure and sudo activity using SPL.



\## Evidence

\- 01\_Linux\_Log\_Ingestion.png

\- 02\_SSH\_Authentication.png

\- 03\_Sudo\_Activity.png



\## Status

Day 12 – Completed

