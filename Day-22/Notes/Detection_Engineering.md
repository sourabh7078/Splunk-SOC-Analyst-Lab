# Detection Engineering

## Definition

Detection engineering is the process of designing,
developing, validating and maintaining security detections
using relevant security telemetry.

## Detection Lifecycle

1. Identify threat behavior.
2. Identify required telemetry.
3. Develop detection logic.
4. Perform controlled simulations.
5. Validate positive and negative conditions.
6. Map supported behaviors to MITRE ATT&CK.
7. Tune thresholds and severity.
8. Document limitations and evidence.

## SPL Commands Used

- rex: Extract fields from raw XML events.
- eval: Create and normalize fields.
- where: Apply detection conditions.
- bin: Group timestamps into fixed intervals.
- stats: Aggregate security events.
- match: Identify patterns using regular expressions.
- table: Display relevant investigation fields.
- makeresults: Generate synthetic test records.

## Technical Findings

Windows Security and Sysmon logs were successfully ingested.

Manual XML extraction was required for selected event fields.

Matching Windows Event Record IDs confirmed end-to-end
forwarding of newly generated failed authentication events.

Synthetic tests validated threshold logic without risking
additional account lockouts.
