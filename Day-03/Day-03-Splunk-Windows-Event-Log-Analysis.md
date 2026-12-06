\# Day 03 – Splunk Windows Event Log Analysis



\## Project

30-Day Splunk SOC Analyst Home Lab



\## Objective

Configure and verify Windows Event Log ingestion into Splunk Enterprise and investigate Windows Security events.



\## Lab Environment



| Component | Details |

|---|---|

| SIEM | Splunk Enterprise 10.6.2.5 |

| SIEM Server | Ubuntu Server 24.04.5 |

| Splunk Server IP | 192.168.170.135 |

| Splunk Web | http://192.168.170.135:8000 |

| Index | soc\_lab |

| Endpoint | Windows 11 |

| Hostname | DESKTOP-BK0PE44 |

| Data Collection | Splunk Universal Forwarder |



\## 1. Splunk Service Recovery



Investigated Splunk Web unavailability and restored the Splunk Enterprise service on Ubuntu Server.



Verified that Splunk Web was accessible again.



\## 2. Windows Universal Forwarder Verification



Verified that the Windows Universal Forwarder service was running and forwarding logs to:



`192.168.170.135:9997`



\## 3. Windows Event Log Ingestion



Verified ingestion of:

\- Windows Security

\- Windows System

\- Windows Application



\### SPL Query – Event Count by Sourcetype



```spl

index=soc\_lab

| stats count by host sourcetype

| sort -count

```



Initial ingestion results:



| Sourcetype | Events |

|---|---:|

| XmlWinEventLog:Security | 4302 |

| XmlWinEventLog:System | 214 |

| XmlWinEventLog:Application | 65 |

| Total | 4581 |



\## 4. Windows Security Event Analysis



Important Windows Security Event IDs:



| Event ID | Description |

|---|---|

| 4624 | Successful Logon |

| 4625 | Failed Logon |

| 4688 | Process Creation |

| 4672 | Special Privileges Assigned |



\### SPL Query – Security Event Analysis



```spl

index=soc\_lab sourcetype="XmlWinEventLog:Security"

| stats count by EventCode

| sort -count

```



\## 5. SOC Analyst Learning



\- Splunk Enterprise service troubleshooting

\- Universal Forwarder verification

\- Windows Event Log ingestion

\- Security event monitoring

\- SPL search and statistical analysis

\- Windows authentication event identification



\## 6. Evidence



Screenshots are available in this folder and demonstrate Splunk service recovery, Windows Universal Forwarder status, and event ingestion verification.



\## Conclusion



Day 03 successfully restored Splunk Web access and verified Windows 11 Security, System, and Application event ingestion into the `soc\_lab` index.



\*\*Project:\*\* 30-Day Splunk SOC Analyst Home Lab  

\*\*Day:\*\* 03  

\*\*Status:\*\* Practical work and screenshot evidence recorded.



