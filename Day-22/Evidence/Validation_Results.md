# Day 22 - Validation Results

Date: 01 January 2027

## Telemetry Validation

| Metric | Observed Result |
|---|---:|
| Initial total events | 7581 |
| Initial host-sourcetype combinations | 8 |
| Reporting hosts | 3 |
| Windows Security validation events | 2439 |
| Security Event IDs | 16 |
| Sysmon process creation validation events | 526 |
| Security Event ID 4688 | 530 |
| Security Event ID 4624 | 22 |

## DET-022-01

Host: DESKTOP-BK0PE44
Account: HACKER
Source IP: 127.0.0.1

Four historical failed logons were observed in one bucket.
Two new failed logons were observed in another bucket.

Windows Record IDs 394149 and 394150 were matched in Splunk.

| Test | Result | Status |
|---|---|---|
| Real below-threshold test - 4 events | Zero results | Passed |
| Real below-threshold test - 2 events | Zero results | Passed |
| Synthetic positive - 5 events | One result | Passed |
| Synthetic negative - 4 events | Zero results | User-reported pass |
| Real positive threshold test | Not completed | Pending |

## DET-022-02

Three encoded PowerShell process creation events detected.

UTC timestamps:
- 14:42:31.435
- 10:45:10.007
- 10:42:26.875

Positive telemetry test: Passed.
Negative-control test: Pending.

## DET-022-03

Three system discovery process creation events detected.

| UTC Time | Process |
|---|---|
| 14:43:45.365 | hostname.exe |
| 14:43:35.694 | systeminfo.exe |
| 14:36:21.752 | hostname.exe |

Positive telemetry test: Passed.
Negative-control test: Pending.

## Audit Policy

Logon: Success and Failure
Process Creation: Success and Failure
Account Lockout Threshold: 10
Account Lockout Duration: 10 minutes
Observation Window: 10 minutes

## Conclusion

Three detection rules were developed and tested at varying
levels of validation.

Two detections passed real positive telemetry tests.
The brute-force detection passed synthetic positive testing
and real below-threshold testing.

Outstanding limitations are documented without claiming
complete end-to-end detection coverage.
