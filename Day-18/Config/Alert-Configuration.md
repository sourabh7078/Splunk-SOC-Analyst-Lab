# Splunk Alert Configuration

## Primary Monitoring Alert

| Setting | Value |
|---|---|
| Name | SOC - Windows Brute Force Detection |
| Application | Search |
| Owner | admin |
| Permissions | Private |
| Alert Type | Scheduled |
| Cron | */5 * * * * |
| Earliest | -10m@m |
| Latest | -5m@m |
| Trigger | Number of Results greater than 0 |
| Alert Tracking | Enabled |
| UI Severity | Medium |
| Retention | 24 hours |
| Final Status | Enabled |

## Detection Logic

- Minimum 10 failures within five minutes.
- 10-19 failures: Medium severity.
- 20 or more failures: High severity.
- Group by source IP, username and destination host.
- Five-minute ingestion delay.

## Temporary Validation Alert

| Setting | Value |
|---|---|
| Name | TEST - Synthetic Brute Force Alert |
| Cron | */1 * * * * |
| Trigger Type | Custom |
| Trigger Condition | search failed_attempts>=10 |
| Synthetic Failures | 25 |
| Severity | High |
| Alert Tracking | Enabled |
| Triggered Count | 1 |
| Final Status | Disabled |

## REST API Cleanup

The temporary alert was disabled through an authenticated
POST request to the saved search REST endpoint.

- Parameter: disabled=1
- HTTP response: 200
- Final disabled value: true

No passwords or authentication tokens are stored here.

## Operational Limitations

Static alert severity differs from dynamic SPL severity.
Fixed windows can miss boundary-spanning failures.
Late-arriving events may be missed.
Synthetic alert firing does not prove positive firing
of the original Windows monitoring alert.
