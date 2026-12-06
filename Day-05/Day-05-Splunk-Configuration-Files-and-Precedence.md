\# Day 05 – Splunk Configuration Files and Precedence



\## Objective



Understand Splunk configuration files, configuration directory structure, configuration precedence, backup practices, and configuration troubleshooting using `btool`.



\## Lab Environment



| Component | Details |

|---|---|

| Splunk Enterprise | 10.6.2.5 |

| Operating System | Ubuntu Server 24.04.5 LTS |

| Splunk Server IP | 192.168.170.135 |

| Splunk Installation Path | /opt/splunk |

| Configuration Directory | /opt/splunk/etc |



\## 1. Splunk Configuration Directory



Explored the Splunk configuration directory:



```bash

cd /opt/splunk/etc

ls -la

```



Important configuration locations:



\- `system/default/` – Default configuration files.

\- `system/local/` – Local system-level configuration.

\- `apps/` – Application-specific configurations.

\- `users/` – User-specific application settings.



\## 2. Important Splunk Configuration Files



| Configuration File | Purpose |

|---|---|

| inputs.conf | Defines data inputs and monitoring |

| outputs.conf | Configures forwarding destinations |

| props.conf | Defines parsing and field extraction settings |

| transforms.conf | Defines transformations and routing rules |

| server.conf | Controls Splunk server settings |

| indexes.conf | Defines index configuration |

| web.conf | Controls Splunk Web settings |

| authentication.conf | Configures authentication settings |



\## 3. Configuration Precedence



Studied how Splunk determines effective configuration values when settings are defined in multiple configuration locations.



Important concepts:



\- System default configurations provide baseline settings.

\- Application configurations can provide app-specific settings.

\- Local configuration files override corresponding default settings within their applicable context.

\- Configuration context and precedence rules determine the effective value.



\## 4. Configuration Backup



Created a backup directory:



```bash

sudo mkdir -p /opt/splunk/config-backup/day05

```



Backed up configuration files from:



```text

/opt/splunk/etc/system/local/

```



Backup destination:



```text

/opt/splunk/config-backup/day05/

```



Verified the backup:



```bash

sudo ls -lh /opt/splunk/config-backup/day05/

```



\### Backup Verification



The following six files were present:



\- migration.conf

\- passwords.conf

\- README

\- restmap.conf

\- server.conf

\- web.conf



\## 5. Configuration Troubleshooting with btool



Studied the use of Splunk's `btool` utility to inspect effective configuration settings.



Example commands:



```bash

cd /opt/splunk/bin



sudo ./splunk btool server list --debug



sudo ./splunk btool inputs list --debug



sudo ./splunk btool outputs list --debug

```



The `--debug` option helps identify which configuration file supplies a particular setting.



\## 6. Skills Practiced



\- Splunk configuration directory navigation

\- Understanding configuration file purposes

\- Configuration precedence concepts

\- Configuration backup and verification

\- Splunk `btool` troubleshooting

\- Linux file permissions

\- Splunk administration fundamentals



\## Conclusion



Day 05 focused on Splunk configuration management and administration. Explored important configuration files, studied configuration precedence, created a backup of the local configuration directory, and learned how `btool` helps troubleshoot effective configuration settings.



These skills are important for Splunk administration, SOC infrastructure maintenance, and configuration troubleshooting.

