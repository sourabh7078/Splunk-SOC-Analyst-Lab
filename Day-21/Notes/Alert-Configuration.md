# Scheduled Alert Configuration

- Platform: Splunk Enterprise 10.6.2.5
- Index: soc_lab
- Alert: SOC - Multiple Failed Login Attempts
- Event ID: 4625
- Alert type: Scheduled
- Cron: */5 * * * *
- Earliest: -5m@m
- Latest: @m
- Threshold: 3 failed attempts
- Grouping: Host, TargetUser, SourceIP
- Trigger condition: Number of results > 0
- Trigger mode: Once (Digest)
- Throttle: 10 minutes
- Severity: Medium
- Action: Add to Triggered Alerts
- Owner: admin
- Sharing: Private

## Validation

Configuration verified using Splunk REST searches.
Two triggered alerts were observed.
The corrected five-minute scheduled alert fired at
15:00:00 UTC on 26 December 2026.

Actual duplicate suppression behavior remains unverified.
Email notification was not tested.
