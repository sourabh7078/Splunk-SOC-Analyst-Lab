# Day 20 - SOC Interview Questions and Answers

## Q1. How would you correlate a process with its network connection?

I correlate Sysmon Event ID 1 and Event ID 3 using hostname and ProcessGuid. I validate the process image, user, command line, parent process, source IP, destination IP, port, protocol and timestamp.

## Q2. Why is ProcessGuid preferred over PID?

Windows can reuse process IDs. ProcessGuid helps distinguish separate process instances.

## Q3. What does Sysmon Event ID 3 record?

Network connection information, including process identity, source and destination addresses, ports and protocol, subject to Sysmon configuration.

## Q4. What does Initiated=true indicate?

The recorded connection was initiated by the monitored process.

## Q5. What if the process creation event is missing?

I expand the search window and verify Sysmon configuration, forwarding, ingestion and index health.

## Q6. Is UDP port 137 traffic always malicious?

No. It is commonly associated with NetBIOS name services. Unexpected public destinations require additional investigation.

## Q7. How would you monitor Linux network activity?

I would use journal logs, firewall logs, audit telemetry and socket or flow monitoring, depending on available coverage.

## Q8. What is the purpose of a network monitoring dashboard?

To summarize outbound activity, destination addresses, ports, protocols, processes and unusual activity patterns.
