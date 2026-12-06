\# Day 04 – Splunk Multi-Platform Log Onboarding



\## Objective

Onboard Windows Server 2025 and Kali Linux into the Splunk SOC Analyst Home Lab using Splunk Universal Forwarder (UF).



\## Lab Environment



| Component | Details |

|---|---|

| Splunk Enterprise | 10.6.2.5 |

| Splunk Server OS | Ubuntu Server 24.04.5 LTS |

| Splunk Server IP | 192.168.170.135 |

| Receiving Port | TCP 9997 |

| Index | soc\_lab |

| Windows Server | Windows Server 2025 |

| Windows Server Hostname | WIN-4H4NH1MFR6V |

| Windows Server IP | 192.168.170.137 |

| Kali Linux IP | 192.168.170.129 |

| Universal Forwarder | 10.6.2.5 |



\## 1. Windows Server 2025 Onboarding



\- Installed Splunk Universal Forwarder 10.6.2.5.

\- Configured the forwarding destination as `192.168.170.135:9997`.

\- Verified that the SplunkForwarder Windows service was running.

\- Verified the active forwarding connection.

\- Confirmed Windows Server events in the `soc\_lab` index.



\### Sample SPL



```spl

index=soc\_lab host="WIN-4H4NH1MFR6V"

| stats count by sourcetype

```



\## 2. Kali Linux Onboarding



\- Installed Splunk Universal Forwarder 10.6.2.5.

\- Configured the forwarding destination as `192.168.170.135:9997`.

\- Added the `splunkfwd` user to the `systemd-journal` group.

\- Configured journal export to `/var/log/kali-journal.log`.

\- Created and enabled the `kali-journal-export.service` systemd service.

\- Configured the Universal Forwarder to monitor the exported journal log.

\- Used index `soc\_lab` and sourcetype `kali:journal`.



\### Sample SPL



```spl

index=soc\_lab host=kali sourcetype="kali:journal"

| stats count

```



\## 3. Data Verification



Verified that Kali Linux events were searchable in Splunk.



Initial verification returned 164 events for:



\- Host: `kali`

\- Sourcetype: `kali:journal`

\- Index: `soc\_lab`



Windows Server events were also visible in Splunk.



\## 4. Skills Practiced



\- Splunk Universal Forwarder installation

\- Windows Server log onboarding

\- Linux systemd journal collection

\- Linux permissions and group management

\- systemd service configuration

\- Splunk forwarding verification

\- Multi-platform log ingestion

\- SPL-based event validation



\## Conclusion



Successfully onboarded Windows Server 2025 and Kali Linux into the Splunk SOC Analyst Home Lab. Verified that both systems could forward logs to Splunk Enterprise and that Kali journal events were searchable in the `soc\_lab` index.



Day 04 strengthened practical experience in multi-platform log collection and SOC infrastructure monitoring.

