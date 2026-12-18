# Day 18 - Practical Result Note

Date: 18 December 2026
Platform: Splunk Enterprise 10.6.2.5
Index: soc_lab
Status: Practical Completed

## Objective

Detect brute force, password spraying and distributed
authentication failures using threshold-based SPL searches.

## Actual Baseline

- Initial log ingestion: 41,029 events
- Security events: 7,970
- Successful logons: 224
- Seven-day failed logons: 14
- Administrator failures: 7
- HACKER account failures: 7
- Maximum failures per five-minute group: 4
- Unknown source events: 1

## Synthetic Detection Results

| Detection | Result | Severity | Status |
|---|---|---|---|
| Brute Force | 12 failures | Medium | PASS |
| Brute Force | 25 failures | High | PASS |
| Password Spraying | 6 unique users | High | PASS |
| Distributed Brute Force | 6 IPs, 12 failures | High | PASS |

## Alert Validation

- SOC scheduler status: Success
- SOC scheduler runtime: 0.175 seconds
- Synthetic scheduler runtime: 0.051 seconds
- Triggered synthetic alerts: 1
- REST API update: HTTP 200
- Original SOC alert: Enabled
- Temporary TEST alert: Disabled

## Troubleshooting Performed

- Resolved EventCode extraction issue using raw XML rex.
- Corrected narrow search time range.
- Configured alert tracking.
- Corrected custom alert trigger syntax.
- Resolved REST API authentication issue.
- Disabled temporary test alert using REST API.

## Conclusion

Successfully implemented authentication detection searches,
initial threshold tuning, scheduled brute force monitoring,
synthetic alert validation and temporary alert cleanup.

## Limitations

Synthetic tests do not represent actual attacks.
The original monitoring alert's positive end-to-end firing
remains unverified. Thresholds are provisional.
Password spraying and distributed brute force searches
were not deployed as scheduled alerts.
