\# Day 10 – Splunk Monitoring, Backup \& Maintenance



\## Objective

Perform Splunk Enterprise monitoring, license usage analysis, configuration backup, system health checks, log review, and multi-source ingestion verification.



\## Lab Environment



| Component | Details |

|---|---|

| SIEM | Splunk Enterprise 10.6.2.5 |

| Splunk Server | Ubuntu Server 24.04.5 |

| Splunk Server IP | 192.168.170.135 |

| Receiving Port | 9997 |

| Index | soc\_lab |

| Monitored Endpoints | Windows 11, Windows Server 2025, Kali Linux |



\## 1. Monitoring Console – Forwarder Monitoring



Enabled Forwarder Monitoring through Splunk Monitoring Console.



Verified Windows 11 Universal Forwarder:



\- Host: DESKTOP-BK0PE44

\- IP: 192.168.170.1

\- Version: 10.6.2.5

\- Receiver Count: 1

\- Connection Count: 55

\- Average Data Rate: 3.69 KB/s

\- Average Events Rate: 3.98 events/s



\## 2. License Usage Monitoring



Reviewed today's license consumption.



| Metric | Value |

|---|---:|

| Daily Entitlement | 0.488 GB |

| Raw Ingest | 0.006 GB |

| Effective Consumption | 0.006 GB |



No license pool or peer warnings were observed.



\## 3. Historic License Usage



Reviewed the Historic License Usage dashboard to understand historical ingestion and consumption trends.



\## 4. Configuration Backup



Created a backup of the Splunk configuration directory.



Backup location:



`/opt/splunk/config-backup/day10/`



Backup archive:



` splunk-etc-day10.tar.gz`



Backup size: 726 MB



SHA256 checksum:



`153548d3aaf01f0586f9e56d6f059bf65419543ea39954c0aae82979ffe77789`



Verification:



\- Archive integrity test: PASS

\- SHA256 verification: PASS

\- Checksum result: OK



\## 5. Recovery and Service Verification



Verified Splunk Enterprise service status using the Splunk CLI under the `splunk` service account.



\- Splunkd: Running

\- Main PID: 2306

\- Helper processes: Running



No restore operation was performed.



\## 6. System Health Monitoring



| Resource | Observed Status |

|---|---|

| Disk Usage | 17% |

| Available Disk Space | 78 GB |

| RAM Available | 5.8 GiB |

| Swap Usage | 12 KiB |

| CPU Load Average | 0.10, 0.15, 0.22 |

| CPU Cores | 4 |



System resources were healthy during the check.



\## 7. Splunk Log Review and HEC Investigation



Reviewed recent Splunk internal log messages.



Observed an HEC connection-cache disabled message.



Configuration inspection confirmed:



\- HEC stanza: `\[http]`

\- HEC port: 8088

\- HEC status: Disabled (`disabled = 1`)

\- Port 8088: Not listening



HEC was intentionally left disabled because this lab currently uses Universal Forwarders over TCP port 9997.



The observed HEC message did not establish a Universal Forwarder ingestion failure.



\## 8. Multi-Host Event Ingestion Verification



Executed:



```spl

index=soc\_lab

| stats count by host

```



Observed results for the selected 24-hour period:



| Host | Events |

|---|---:|

| DESKTOP-BK0PE44 | 6548 |

| WIN-4H4NH1MFR6V | 204 |

| ubuntu | 212 |

| Total | 6964 |



\## 9. Kali Linux Ingestion Troubleshooting



Investigated why Kali events were not appearing in the initial 24-hour search.



Verified:



\- `kali-journal-export.service` was active.

\- `/var/log/kali-journal.log` contained fresh journal entries.

\- Splunk Universal Forwarder was running.

\- `inputs.conf` was configured correctly.

\- `splunkfwd` had read access to the log file.

\- TCP connection to `192.168.170.135:9997` was established.



\### Kali inputs.conf



```ini

\[default]

host = kali



\[monitor:///var/log/kali-journal.log]

disabled = 0

index = soc\_lab

sourcetype = kali:journal

```



\### Final Recent Ingestion Verification



Executed:



```spl

index=soc\_lab host=kali sourcetype="kali:journal" earliest=-15m

| stats count

```



Result: \*\*996 events\*\*



This confirmed recent Kali event ingestion was working.



Note: The exact cause of the initial recent-event gap was not conclusively established.



\## 10. Key Learning Outcomes



\- Monitoring Console and forwarder monitoring.

\- License usage and historical ingestion analysis.

\- Splunk configuration backup and checksum validation.

\- Service status and system resource monitoring.

\- Internal Splunk log investigation.

\- HEC versus Universal Forwarder ingestion.

\- Troubleshooting multi-source log ingestion.

\- Verifying event delivery using SPL.



\## Project Status



\*\*Day 10: Completed\*\*



The Splunk SOC Home Lab successfully demonstrated monitoring, backup validation, maintenance checks, and multi-platform event ingestion verification.



\## Evidence



Screenshots are available in the `Screenshots` directory.



