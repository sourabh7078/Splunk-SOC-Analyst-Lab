\# Day 06 – Splunk Configuration Inspection and Validation



\## Project

30-Day Splunk SOC Analyst Home Lab



\## Objective

Inspect and validate Splunk Enterprise configuration files, verify the receiving port, and understand how Splunk configuration settings are loaded from different configuration locations.



\## Lab Environment



| Component | Details |

|---|---|

| Splunk Server | Ubuntu Server |

| Splunk Enterprise | 10.6.2.5 |

| Splunk Installation | `/opt/splunk` |

| Receiving Port | TCP 9997 |

| Log Index | `soc\_lab` |



\## Practical 1: Verify Splunk Receiving Port



Command:



```bash

sudo ss -lntp | grep ':9997'

```



Observed result:



\- Splunk process: `splunkd`

\- Listening address: `0.0.0.0`

\- Port: `9997`

\- State: `LISTEN`



This confirms that Splunk Enterprise is listening for incoming forwarder connections on TCP port 9997.



\## Practical 2: Inspect Receiving Configuration with btool



Command:



```bash

sudo /opt/splunk/bin/splunk btool inputs list splunktcp://9997 --debug

```



Observed configuration:



\- Stanza: `\[splunktcp://9997]`

\- Configuration file: `launcher/local/inputs.conf`

\- `connection\_host = ip`

\- `\_rcvbuf = 1572864`

\- `host = $decideOnStartup`

\- `index = default`



The `--debug` option displays the configuration source file for each setting.



\## Practical 3: Inspect props.conf Configuration



Command:



```bash

sudo /opt/splunk/bin/splunk btool props list --debug | head -40

```



The output displayed configuration settings from Splunk system and application directories.



Examples of observed properties:



\- `CHARSET`

\- `DATETIME\_CONFIG`

\- `LINE\_BREAKER\_LOOKBEHIND`

\- `MAX\_EVENTS`

\- `AUTO\_KV\_JSON`



These settings are related to event parsing, character encoding, timestamp recognition, line breaking, and field extraction behavior.



\## Key Learning



1\. Verified that Splunk TCP receiving port 9997 was listening.

2\. Used Splunk btool to inspect effective configuration.

3\. Identified configuration file sources using `--debug`.

4\. Inspected the `inputs.conf` receiving stanza.

5\. Explored `props.conf` parsing-related settings.

6\. Learned how Splunk configuration files are distributed across system and application directories.



\## Important Commands



```bash

sudo ss -lntp | grep ':9997'



sudo /opt/splunk/bin/splunk btool inputs list splunktcp://9997 --debug



sudo /opt/splunk/bin/splunk btool props list --debug | head -40

```



\## Evidence



The Day-06 folder contains 21 practical screenshots documenting the lab work.



\## Conclusion



Day-06 focused on Splunk receiving port verification and configuration inspection using the btool utility. These exercises help build practical knowledge of Splunk configuration troubleshooting and administration.



\---



\*\*Project:\*\* Splunk SOC Analyst Home Lab  

\*\*Day:\*\* 06  

\*\*Platform:\*\* Ubuntu Server / Splunk Enterprise

