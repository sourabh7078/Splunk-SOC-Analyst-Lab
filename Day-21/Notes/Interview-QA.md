# Day 21 - SOC Analyst Interview Questions

## Q1. What are your first steps when a SIEM alert fires?

Validate the alert, review the underlying events,
identify affected assets, correlate relevant telemetry,
classify the activity, escalate when necessary,
and document all findings.

## Q2. What is a scheduled alert?

A saved search that executes at configured intervals
and triggers an action when its conditions are satisfied.

## Q3. What is alert throttling?

A mechanism that suppresses repeated notifications
for a configured period to reduce alert fatigue.

## Q4. What is Event ID 4625?

A Windows Security event indicating a failed logon.

## Q5. What is Event ID 4624?

A Windows Security event indicating a successful logon.

## Q6. Why correlate failed and successful logins?

Repeated failures followed by success can indicate
password guessing, but additional evidence is needed
to establish malicious activity.

## Q7. What is RBAC?

Role-Based Access Control restricts resources and
operations according to assigned roles and permissions.

## Q8. What is a benign positive?

A detection that correctly identifies the configured
activity, but investigation establishes a legitimate cause.

## Q9. How do you verify a scheduled search?

Review scheduler logs, execution status, result counts,
saved search configuration and triggered alert records.

## Q10. Why tune alert thresholds?

To balance detection coverage, false positives,
operational workload and alert fatigue.
