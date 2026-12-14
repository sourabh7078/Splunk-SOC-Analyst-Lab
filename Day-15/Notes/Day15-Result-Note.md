# Day 15 - SPL Statistics and Charts Practice

## Objective
Practice SPL statistics, aggregation, classification and visualization.

## Commands Practiced
- stats count by
- dc()
- values()
- top and rare
- eval and if()
- case()
- chart
- timechart span=1m

## Lab Environment
- Index: soc_lab
- Splunk Enterprise: Ubuntu Server
- Windows Host: DESKTOP-BK0PE44
- Other Hosts: WIN-4H4NH1MFR6V, kali, ubuntu

## Results

### Eval Classification
Total Events: 7,563
- Failed Logon: 2
- Other Event: 7,561

### Case Severity Classification
Total Events: 7,573
- Other: 7,127
- Informational: 228
- Medium: 216
- High: 2

Note: Severity labels are custom practice classifications.

### Chart Analysis
Total Events: 42,202
- Four hosts observed.
- Compared event distribution by host and sourcetype.

### Failed Logon Investigation
Windows Event ID: 4625
- Host: DESKTOP-BK0PE44
- Account: HACKER
- Failed Attempts: 2
- Source IP: 127.0.0.1
- Logon Type: 2 (Interactive)

Finding: Two failed local interactive logon attempts. No evidence here establishes an external attack or account compromise.

## Key Learning
- stats: Statistical aggregation.
- chart: Categorical visualization.
- timechart: Time-based trend analysis.
- eval: Create or calculate fields.
- case: Multiple conditional classifications.
- top and rare: Identify frequent and infrequent values.

## Conclusion
Completed hands-on SPL statistics, event classification, visualization and Windows failed-logon investigation.
