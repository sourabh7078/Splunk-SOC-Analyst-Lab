# Day 21 - Practical Result

Date: 26 December 2026

## Verified Achievements

- Windows Security log ingestion.
- Manual XML field extraction.
- Failed-login detection.
- Scheduled alert creation.
- Five-minute detection window.
- Live scheduled alert firing.
- Seven successful scheduler executions observed.
- Two triggered alerts recorded.
- Four failed logins followed by successful authentication.
- Advanced streamstats correlation.
- Private alert visibility restriction.
- SOC triage playbook.

## Troubleshooting

Resolved missing Windows event fields using rex.
Corrected the saved search window from 24 hours to 5 minutes.
Resolved streamstats incompatibility by using current=t
with time_window=5m.

## RBAC Findings

The admin account could view its private alert.
The sourabh account, assigned the default user role,
returned zero results for the private alert.

## Limitations

- Ten-minute throttling configuration verified.
- Actual suppression behavior not verified.
- Email notification not tested.
- Threshold of 3 retained for the validated lab rule.
- Proposed threshold of 5 not tested.
- Custom SOC Analyst role was not tested.

## Conclusion

Core scheduled alerting, authentication correlation,
and non-admin visibility restrictions were validated.
Remaining tests are documented separately.
