\# Day 07 – Splunk Field Extraction \& Authentication Analysis



\## Project

\*\*30-Day Splunk SOC Analyst Home Lab\*\*



\## Objective

The objective of Day 07 was to perform authentication log analysis across Windows 11 and Kali Linux using Splunk Enterprise.



Key activities:

\- Windows Security Event ID 4625 analysis

\- Field extraction using Splunk `rex`

\- Failed logon investigation

\- Linux PAM authentication failure analysis

\- Cross-platform SOC detection using SPL



\## Lab Environment



| Component | Details |

|---|---|

| SIEM | Splunk Enterprise 10.6.2.5 |

| SIEM Server | Ubuntu Server |

| Splunk Server IP | 192.168.170.135 |

| Index | `soc\_lab` |

| Windows Endpoint | DESKTOP-BK0PE44 |

| Linux Endpoint | kali |

| Data Collection | Splunk Universal Forwarder |

| Log Sources | Windows Security Logs, Kali Journal Logs |



\## 1. Windows Security Event Analysis



Windows Event ID 4625 represents a failed logon attempt.



\### SPL Query – Event ID Extraction



```spl

index=soc\_lab sourcetype="XmlWinEventLog:Security"

| rex field=\_raw "<EventID>(?<EventCode>\\d+)</EventID>"

| stats count by EventCode

| sort -count

```



\### Result

Detected Windows security events including:

\- 4624 – Successful logon

\- 4625 – Failed logon

\- 4688 – Process creation

\- 4672 – Special privileges assigned



\## 2. Windows Failed Logon Field Extraction



```spl

index=soc\_lab sourcetype="XmlWinEventLog:Security"

| rex field=\_raw "<EventID>(?<EventCode>\\d+)</EventID>"

| search EventCode=4625

| rex field=\_raw "<Data Name='TargetUserName'>(?<username>\[^<]+)</Data>"

| rex field=\_raw "<Data Name='IpAddress'>(?<src\_ip>\[^<]+)</Data>"

| rex field=\_raw "<Data Name='LogonType'>(?<logon\_type>\[^<]+)</Data>"

| table \_time host username src\_ip logon\_type

| sort -\_time

```



\### Findings

\- Windows endpoint: `DESKTOP-BK0PE44`

\- Account: `HACKER`

\- Source IP: `127.0.0.1`

\- Logon Type: `2` (Interactive)

\- Two failed logon attempts were identified for this account.



\## 3. Repeated Failed Logon Detection



```spl

index=soc\_lab sourcetype="XmlWinEventLog:Security"

| rex field=\_raw "<EventID>(?<EventCode>\\d+)</EventID>"

| search EventCode=4625

| rex field=\_raw "<Data Name='TargetUserName'>(?<username>\[^<]+)</Data>"

| rex field=\_raw "<Data Name='IpAddress'>(?<src\_ip>\[^<]+)</Data>"

| stats count by host username src\_ip

| where count >= 2

| sort -count

```



\### Five-Minute Detection



```spl

index=soc\_lab sourcetype="XmlWinEventLog:Security"

| rex field=\_raw "<EventID>(?<EventCode>\\d+)</EventID>"

| search EventCode=4625

| rex field=\_raw "<Data Name='TargetUserName'>(?<username>\[^<]+)</Data>"

| rex field=\_raw "<Data Name='IpAddress'>(?<src\_ip>\[^<]+)</Data>"

| bin \_time span=5m

| stats count by \_time host username src\_ip

| where count >= 2

| sort -count

```



\### Finding

Two failed logon attempts for `HACKER` were observed within the same five-minute window.



\## 4. Kali Linux Authentication Analysis



Kali Linux authentication events were collected through the Splunk Universal Forwarder using the `kali:journal` sourcetype.



\### SPL Query



```spl

index=soc\_lab host=kali sourcetype="kali:journal"

("Failed password" OR "authentication failure" OR "Invalid user" OR "pam\_unix")

| table \_time host sourcetype \_raw

| sort -\_time

```



\### Authentication Failure Count



```spl

index=soc\_lab host=kali sourcetype="kali:journal"

"authentication failure"

| rex field=\_raw "user=(?<username>\\S+)"

| stats count by host username

```



\### Findings

\- Host: `kali`

\- Username: `kali`

\- Authentication failures: 2

\- Log source: Linux PAM / LightDM

\- The observed failures were associated with graphical login authentication, not SSH.



\## 5. Combined Windows + Kali SOC Detection



The following SPL query normalizes Windows and Linux authentication fields and provides a combined detection summary.



```spl

index=soc\_lab

| rex field=\_raw "<EventID>(?<xml\_event\_code>\\d+)</EventID>"

| rex field=\_raw "<Data Name='TargetUserName'>(?<win\_username>\[^<]+)</Data>"

| rex field=\_raw "<Data Name='IpAddress'>(?<win\_src\_ip>\[^<]+)</Data>"

| rex field=\_raw "user=(?<linux\_username>\\S+)"

| eval EventCode=coalesce(EventCode,xml\_event\_code)

| eval username=coalesce(win\_username,linux\_username)

| eval src\_ip=coalesce(win\_src\_ip,"Unknown")

| eval detection=case(

&#x20;   EventCode="4625","Windows Failed Logon",

&#x20;   sourcetype="kali:journal" AND like(\_raw,"%authentication failure%"),"Kali Authentication Failure"

&#x20;   )

| where isnotnull(detection)

| stats count by host detection username src\_ip

| sort -count

```



\### Combined Detection Results



| Host | Detection | Username | Source IP | Count |

|---|---|---|---|---:|

| DESKTOP-BK0PE44 | Windows Failed Logon | HACKER | 127.0.0.1 | 2 |

| kali | Kali Authentication Failure | kali | Unknown | 2 |

| DESKTOP-BK0PE44 | Windows Failed Logon | - | ::1 | 1 |



\*\*Total observed failed authentication events: 5\*\*



\## 6. SOC Analyst Investigation Notes



1\. Identified Windows failed logons using Event ID 4625.

2\. Extracted username, source IP and logon type using `rex`.

3\. Detected repeated failed logons within a five-minute window.

4\. Investigated Kali Linux PAM authentication failures.

5\. Built a combined Windows and Kali authentication detection query.

6\. Distinguished local graphical login failures from remote SSH authentication attempts.



\### Important Security Observation

These events are investigation signals, not proof of a brute-force attack. The Windows failures originated from localhost, and the Kali PAM messages did not provide a remote source IP.



\## 7. Skills Practiced



\- Splunk Search Processing Language (SPL)

\- Regular Expression (`rex`) field extraction

\- Windows Security Event Analysis

\- Linux PAM Authentication Analysis

\- Failed Logon Detection

\- Time-based Event Correlation

\- Cross-platform Log Analysis

\- SOC Investigation and Reporting



\## 8. Evidence Screenshots



Save the following screenshots in `Day-07/Screenshots/`:



1\. `01-Windows-EventCode-Analysis.png`

2\. `02-Windows-Failed-Logon-Detection.png`

3\. `03-Kali-PAM-Authentication-Failures.png`

4\. `04-Combined-Windows-Kali-Detection.png`



\## Conclusion



Day 07 successfully demonstrated cross-platform authentication monitoring using Splunk Enterprise. Windows Security logs and Kali Linux authentication logs were analyzed, relevant fields were extracted, repeated failures were identified, and a combined SOC detection summary was created.



\*\*Project:\*\* 30-Day Splunk SOC Analyst Home Lab  

\*\*Day:\*\* 07  

\*\*Status:\*\* Practical analysis and screenshot evidence completed.



