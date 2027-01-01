# Coverage and Blind Spots

## Current Coverage

| Tactic | Detection | Validation |
|---|---|---|
| Credential Access | Potential Brute Force | Partial end-to-end validation |
| Execution | Encoded PowerShell | Positive telemetry test passed |
| Discovery | System Information Discovery | Positive telemetry test passed |

## Identified Gaps

- Incomplete automatic XML field extraction.
- Fixed time-bucket boundary limitations.
- Slow and distributed authentication attempts.
- Alternative PowerShell execution methods.
- Alternative system discovery methods.
- Limited endpoint coverage in the observed search window.
- Domain Controller telemetry not observed during validation.

## Recommended Improvements

- Configure reusable search-time field extractions.
- Implement rolling authentication correlation windows.
- Correlate failed and successful authentication events.
- Review PowerShell script block logging.
- Expand discovery command coverage.
- Validate Domain Controller log ingestion.
- Perform additional positive and negative tests.

## Severity Model

Medium: Suspicious behavior requiring investigation.

Low: Common administrative behavior requiring contextual
analysis before escalation.

Severity should be adjusted using asset criticality,
user context and supporting security evidence.
