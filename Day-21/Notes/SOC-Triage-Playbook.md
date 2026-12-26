# SOC Alert Triage Playbook

## 1. Validate
Review alert logic, threshold and underlying events.

## 2. Scope
Identify affected hosts, accounts and source IP addresses.

## 3. Gather Context
Review logon types, authentication history and timestamps.

## 4. Correlate
Investigate Event ID 4624 following Event ID 4625.
Review relevant endpoint and network telemetry.

## 5. Classify
Determine whether the activity is malicious, benign or
a false positive based on available evidence.

## 6. Escalate
Escalate suspicious activity to SOC L2.
Recommend containment according to incident response policy.

## 7. Document
Record findings, timeline, evidence and analyst decisions.

## 8. Close
Close authorized lab activity after confirmation.
Do not assume account compromise from correlation alone.
