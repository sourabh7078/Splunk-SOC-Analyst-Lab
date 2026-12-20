# Day 19 - SOC Analyst Interview Q&A

## Q1. What evidence would you use to investigate suspicious PowerShell?
I would examine PowerShell 4104, Security 4688 and
Sysmon 1 events. I would review script content,
command-line arguments, process IDs, parent processes,
executing users, hashes and network activity.

## Q2. What is Event ID 4104?
It records PowerShell script block content when
appropriate logging is enabled.

## Q3. What is Event ID 4688?
It records Windows process creation activity.

## Q4. What is Sysmon Event ID 1?
It provides detailed process creation telemetry,
including command line and parent process information.

## Q5. Is an encoded PowerShell command always malicious?
No. Administrators and automation tools may use encoded
commands legitimately. Context and content must be reviewed.

## Q6. Why is Office spawning PowerShell suspicious?
It may indicate document-based execution, although
legitimate automation must also be considered.

## Q7. Why correlate multiple log sources?
Correlation provides additional evidence, improves
visibility and helps validate suspicious activity.

## Q8. Why convert hexadecimal process IDs?
Windows Security events can represent process IDs in
hexadecimal while other sources use decimal.

## Q9. What is PID reuse?
Windows can assign a previously used process ID to
a new process. Time and process identity must be checked.

## Q10. How would you reduce false positives?
Baseline normal activity, verify user context, review
command content and tune detections for approved workflows.
