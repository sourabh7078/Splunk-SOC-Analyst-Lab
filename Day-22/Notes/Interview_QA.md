# Detection Engineering - Interview Questions

## Q1. What is detection engineering?

Detection engineering is the process of developing, testing,
tuning and maintaining security detections using available
telemetry and threat intelligence.

## Q2. How does MITRE ATT&CK help detection engineering?

MITRE ATT&CK provides a structured knowledge base of adversary
tactics and techniques. It helps engineers identify relevant
behaviors, determine telemetry requirements, develop detection
rules and assess coverage gaps.

## Q3. What is the difference between detection and alerting?

A detection identifies activity matching security logic.
An alert is generated when configured trigger conditions
are satisfied.

## Q4. How do you validate a detection?

Generate controlled test activity, verify source telemetry,
execute the detection, compare expected and actual results,
and perform positive and negative testing.

## Q5. What is a detection blind spot?

A behavior that cannot be identified using existing detection
logic or available security telemetry.

## Q6. How do you reduce false positives?

Review historical activity, tune thresholds, enrich events
with context and identify legitimate administrative behavior.

## Q7. Why is synthetic testing useful?

Synthetic testing validates detection logic without requiring
potentially disruptive endpoint activity. It does not replace
end-to-end telemetry validation.

## Q8. How did you resolve missing Splunk fields?

I inspected raw Windows XML events and used SPL rex commands
to extract event IDs, usernames, source IP addresses, process
images, command lines and process identifiers.

## Q9. Does MITRE mapping confirm an attack?

No. MITRE mapping identifies relevant behaviors. Additional
evidence is required to determine malicious intent.

## Q10. Explain your Day 22 practical.

I developed three SPL detections covering potential brute
force, encoded PowerShell execution and system discovery.

I validated authentication telemetry and threshold logic
using real below-threshold events and synthetic unit tests.

PowerShell and system discovery positive tests returned
three matching events each. I documented detection severity,
prerequisites, tuning opportunities and coverage limitations.
