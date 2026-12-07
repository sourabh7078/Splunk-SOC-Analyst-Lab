\# Day 09 – Splunk Forwarder Management \& Deployment Server



\## Objective

Configure Splunk Deployment Server, register a Universal Forwarder, create a Server Class, deploy an application, and troubleshoot receiver connectivity.



\## Lab Environment



| Component | Details |

|---|---|

| Splunk Enterprise | Ubuntu Server |

| Splunk Server IP | 192.168.170.135 |

| Deployment Server Port | 8089 |

| Receiving Port | 9997 |

| Universal Forwarder | Windows 11 |

| Windows Host | DESKTOP-BK0PE44 |

| Splunk Version | 10.6.2.5 |



\## Tasks Completed



1\. Enabled Splunk Deployment Server.

2\. Configured Windows Universal Forwarder to phone home to `192.168.170.135:8089`.

3\. Verified Deployment Server connectivity.

4\. Created Server Class: `Windows\_Universal\_Forwarders`.

5\. Registered Windows UF as a deployment client.

6\. Created deployment app: `Day09\_Windows\_App`.

7\. Successfully deployed the app to the Windows Universal Forwarder.

8\. Backed up the original `outputs.conf`.

9\. Simulated incorrect receiver configuration using port `9998`.

10\. Verified that the incorrect receiver became inactive.

11\. Restored the correct receiver `192.168.170.135:9997`.

12\. Verified successful forwarding after recovery.



\## Verification



\### Deployment Client

\- Host: `DESKTOP-BK0PE44`

\- Status: OK

\- Server Class: `Windows\_Universal\_Forwarders`



\### Deployment App

\- App: `Day09\_Windows\_App`

\- Deployment status: Successfully received by Windows UF.



\### Receiver Recovery

\- Correct receiver: `192.168.170.135:9997`

\- Final status: Active

\- Inactive forwards: None



\## Important Ports



| Port | Purpose |

|---|---|

| 8089 | Splunk Management / Deployment Server communication |

| 9997 | Splunk receiving port for forwarded data |

| 8000 | Splunk Web Interface |



\## Interview Question



\*\*Q: What is the difference between a Deployment Server and a Receiver?\*\*



\*\*Answer:\*\* A Deployment Server centrally manages Universal Forwarders and distributes configuration apps through deployment clients. A Receiver accepts forwarded event data from Universal Forwarders, typically on port 9997. Both roles can run on the same Splunk Enterprise instance, but their functions and ports are different.



\## Evidence



Screenshots in this folder document:

\- Deployment Server configuration

\- Server Class creation

\- Deployment app delivery

\- Forwarder status and receiver verification

\- Receiver recovery



\## Result



Successfully configured and tested Splunk Deployment Server and Windows Universal Forwarder management. The incorrect receiver configuration was recovered, and the forwarder was restored to the correct active receiver.



\*\*Project:\*\* Splunk SOC Analyst Home Lab  

\*\*Day:\*\* 09



