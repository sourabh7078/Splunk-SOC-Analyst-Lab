# Day 21 - Alerting and SOC Triage

## Objective

Implement and validate scheduled Windows authentication
alerts, investigate suspicious login patterns, and
verify role-based alert visibility in Splunk Enterprise.

## Technologies

- Splunk Enterprise 10.6.2.5
- Splunk Universal Forwarder
- Windows Security Event Logs
- Search Processing Language (SPL)
- REST API
- Role-Based Access Control
- MITRE ATT&CK

## Detection Workflow

Windows Security Logs
    -> Universal Forwarder
    -> Splunk Enterprise
    -> XML Field Extraction
    -> Scheduled Detection
    -> Triggered Alerts
    -> SOC Triage

## Verified Results

| Metric | Result |
|---|---|
| Scheduled executions observed | 7 |
| Successful executions | 7 |
| Execution success rate | 100% |
| Triggered alerts | 2 |
| Detection threshold | 3 |
| Search window | 5 minutes |
| Throttle configuration | 10 minutes |
| Failure-to-success correlation | 1 |
| Prior failed logins | 4 |
| Non-admin private alert visibility | Restricted |

## Detection Use Cases

1. Multiple Windows failed logins.
2. Failed logins followed by successful authentication.
3. Scheduled search execution monitoring.
4. REST-based alert configuration verification.
5. Private alert visibility verification.

## Project Structure

- SPL/ - Detection and verification queries
- Notes/ - Investigation and configuration documentation
- Screenshots/ - Practical evidence
- Evidence/ - Exported search results

## Validation Limitations

Live scheduled alert firing was verified.
Throttle configuration was verified, but actual
suppression behavior remains unverified.
Email notifications and threshold 5 were not tested.

## Security Disclaimer

All testing was conducted in an authorized home lab
for defensive security education.

## Author

Sourabh Kumar Saw
Cybersecurity | SOC Analyst | Security Engineer
