\# Day 08 – Splunk Universal Forwarder on Windows



\## 1. Objective



Configure and verify Splunk Universal Forwarder (UF) on Windows endpoints to collect Windows Event Logs and forward them to Splunk Enterprise.



\## 2. Lab Architecture



| Component | Details |

|---|---|

| Splunk Enterprise | Ubuntu Server 24.04 |

| Splunk Server IP | `192.168.170.135` |

| Receiving Port | `9997` |

| Splunk Index | `soc\_lab` |

| Windows 11 Host | `DESKTOP-BK0PE44` |

| Windows Server 2025 Host | `WIN-4H4NH1MFR6V` |

| UF Version | `10.6.2.5` |



\## 3. Universal Forwarder Verification



Executed on Windows 11 and Windows Server 2025 using Administrator PowerShell:



```powershell

Get-Service SplunkForwarder



\& "C:\\Program Files\\SplunkUniversalForwarder\\bin\\splunk.exe" version



\& "C:\\Program Files\\SplunkUniversalForwarder\\bin\\splunk.exe" list forward-server

```



\### Verification results



\- SplunkForwarder service: Running

\- Universal Forwarder version: 10.6.2.5

\- Build: `b07ce3b48d58`

\- Active forwarding destination: `192.168.170.135:9997`

\- Configured but inactive forwards: None



\## 4. Windows Event Log Configuration



File: `inputs.conf`



Location:



`C:\\Program Files\\SplunkUniversalForwarder\\etc\\system\\local\\inputs.conf`



```ini

\[WinEventLog://Security]

disabled = 0

index = soc\_lab

renderXml = true



\[WinEventLog://System]

disabled = 0

index = soc\_lab

renderXml = true



\[WinEventLog://Application]

disabled = 0

index = soc\_lab

renderXml = true

```



Security, System and Application event channels are enabled.



\## 5. Forwarding Configuration



File: `outputs.conf`



Location:



`C:\\Program Files\\SplunkUniversalForwarder\\etc\\system\\local\\outputs.conf`



```ini

\[tcpout]

defaultGroup = default-autolb-group



\[tcpout:default-autolb-group]

server = 192.168.170.135:9997



\[tcpout-server://192.168.170.135:9997]

```



The configured receiver is Splunk Enterprise at `192.168.170.135:9997`.



\## 6. Network Connectivity Verification



Command:



```powershell

Test-NetConnection 192.168.170.135 -Port 9997

```



Result:



\- Remote address: `192.168.170.135`

\- Remote port: `9997`

\- Source address: `192.168.170.1`

\- Interface: VMware Network Adapter VMnet8

\- `TcpTestSucceeded`: True



TCP connectivity to the Splunk receiving port was successful.



\## 7. Splunk Security Event Analysis



\### Windows Server 2025



Search:



```spl

index=soc\_lab host="WIN-4H4NH1MFR6V" sourcetype="XmlWinEventLog:Security"

```



Result: 56 events returned.



Observed Event ID: `4799`



Event ID 4799 indicates enumeration of a security-enabled local group. The observed events referenced Administrators and Backup Operators groups, with `VSSVC.exe` as the caller process.



These observations alone do not confirm malicious activity.



\### Windows 11



Security event search:



```spl

index=soc\_lab host="DESKTOP-BK0PE44" sourcetype="XmlWinEventLog:Security"

```



Previously observed: 5,102 events.



Notable Event IDs included 4624, 4672 and 4688.



\## 8. Splunk System Event Analysis



\### Windows Server 2025



Search:



```spl

index=soc\_lab host="WIN-4H4NH1MFR6V" sourcetype="XmlWinEventLog:System"

```



Result: 30 events returned.



Event ID distribution:



| Event ID | Count |

|---|---:|

| 7036 | 21 |

| 1014 | 3 |

| 1 | 1 |

| 24 | 1 |

| 32 | 1 |

| 37 | 1 |

| 566 | 1 |

| 6013 | 1 |



Event ID 7036: Service state change.



Event ID 1014: DNS name resolution timeout.



Event ID 6013: System uptime information.



These events are useful for system health and operational monitoring. Review full event details and surrounding activity before classifying an event as suspicious.



\### Windows 11



System event search:



```spl

index=soc\_lab host="DESKTOP-BK0PE44" sourcetype="XmlWinEventLog:System"

```



Previously observed: 268 events.



\## 9. Application Event Analysis – Windows 11



Search:



```spl

index=soc\_lab host="DESKTOP-BK0PE44" sourcetype="XmlWinEventLog:Application"

```



Previously observed: 108 events.



Observed events included application and Windows Defender-related telemetry.



\## 10. Event ID Statistics SPL



For XML-rendered Windows events, extract Event ID from raw XML:



```spl

index=soc\_lab host="WIN-4H4NH1MFR6V" sourcetype="XmlWinEventLog:System"

| rex field=\_raw "<EventID\[^>]\*>(?<EventCode>\\d+)</EventID>"

| stats count by EventCode

| sort - count

```



This query extracts Event IDs and displays event counts for SOC analysis.



\## 11. Universal Forwarder vs Heavy Forwarder



\### Universal Forwarder (UF)



\- Lightweight agent installed on endpoints.

\- Collects machine data such as Windows Event Logs.

\- Forwards data to Splunk Indexers.

\- Uses minimal system resources.

\- Configured using `inputs.conf` and `outputs.conf`.



\### Heavy Forwarder (HF)



\- Full Splunk Enterprise instance configured to forward data.

\- Can perform parsing, filtering, transformation and routing.

\- Useful for preprocessing data and routing it to multiple destinations.

\- Requires more resources than a Universal Forwarder.



\## 12. Interview Questions



\*\*Q1. What is a Splunk Universal Forwarder?\*\*



A: A lightweight agent installed on endpoints to collect machine-generated data and forward it to Splunk Indexers.



\*\*Q2. What is the default Splunk receiving port used in this lab?\*\*



A: TCP port 9997.



\*\*Q3. What is the purpose of inputs.conf?\*\*



A: It defines which data sources and inputs Splunk should collect.



\*\*Q4. What is the purpose of outputs.conf?\*\*



A: It defines the destination and forwarding configuration for collected data.



\*\*Q5. When would you use a Heavy Forwarder?\*\*



A: When data needs preprocessing, filtering, transformation or routing before reaching an Indexer.



\*\*Q6. How do you verify UF forwarding status?\*\*



A: Run `splunk.exe list forward-server` and check the active forwarding destination.



\## 13. Day 08 Conclusion



Successfully verified Splunk Universal Forwarder 10.6.2.5 on Windows 11 and Windows Server 2025.



Confirmed:

\- UF services running.

\- Forwarding destination configured and active.

\- Network connectivity to TCP port 9997 successful.

\- Security and System logs successfully ingested from Windows Server 2025.

\- Windows 11 Security, System and Application event ingestion previously verified.



\*\*Day 08 practical objective achieved.\*\*



Screenshots are maintained separately in the Day-08 evidence folder.



