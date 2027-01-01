# Detection Rules

## DET-022-01 - Potential Brute Force

Purpose: Detect repeated failed authentication attempts.

Data Source: Windows Security
Event ID: 4625
Threshold: Five failures per fixed five-minute bucket
Grouping: Host, username and source IP
Severity: Medium
Candidate MITRE Mapping: T1110

Prerequisites:
- Failed logon auditing.
- Windows Security log forwarding.
- Username and source IP extraction.

False Positives:
- Incorrect passwords.
- Expired credentials.
- Misconfigured applications.

Blind Spots:
- Slow or distributed password guessing.
- Attempts spanning adjacent time buckets.
- Missing authentication telemetry.

Tuning:
- Consider rolling time windows.
- Review logon types and service account behavior.
- Correlate failures with subsequent successful logons.

Severity Rationale:
Repeated failures may indicate credential attacks but
do not establish successful compromise.

Validation:
Real below-threshold tests and synthetic threshold tests
passed. Real positive threshold testing remains pending.

## DET-022-02 - Encoded PowerShell

Purpose: Identify PowerShell processes using encoded arguments.

Data Source: Sysmon
Event ID: 1
Threshold: One matching event
Severity: Medium
MITRE Mapping: T1059.001

Prerequisites:
- Sysmon process creation logging.
- Command-line and image field extraction.

False Positives:
- Administrative automation.
- Legitimate encoded scripts.

Blind Spots:
- Unencoded PowerShell execution.
- Alternative script execution methods.
- Missing process telemetry.

Tuning:
- Review parent processes and user context.
- Identify approved automation.
- Correlate with additional PowerShell telemetry.

Severity Rationale:
Encoded execution warrants investigation but may be benign.

Validation:
Three matching process creation events observed.
Negative-control testing remains pending.

## DET-022-03 - System Information Discovery

Purpose: Identify systeminfo.exe and hostname.exe execution.

Data Source: Sysmon
Event ID: 1
Threshold: One matching event
Severity: Low
MITRE Mapping: T1082

Prerequisites:
- Sysmon process creation logging.
- Image and command-line field extraction.

False Positives:
- IT troubleshooting.
- Asset inventory.
- Administrative activities.

Blind Spots:
- WMI-based discovery.
- API-based discovery.
- Alternative discovery utilities.

Tuning:
- Correlate multiple discovery commands.
- Review parent processes and user context.

Severity Rationale:
System discovery commands are common administrative tools.

Validation:
Three matching events observed, including two hostname.exe
executions and one systeminfo.exe execution.

Negative-control testing remains pending.
