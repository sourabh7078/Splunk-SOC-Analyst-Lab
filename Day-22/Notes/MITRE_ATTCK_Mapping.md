# MITRE ATT&CK Mapping

| Detection | Tactic | Tactic ID | Technique | Technique ID |
|---|---|---|---|---|
| DET-022-01 | Credential Access | TA0006 | Brute Force | T1110 |
| DET-022-02 | Execution | TA0002 | PowerShell | T1059.001 |
| DET-022-03 | Discovery | TA0007 | System Information Discovery | T1082 |

## Mapping Justification

### T1110 - Brute Force

Repeated incorrect-password authentication events were
observed. Synthetic testing validated the detection threshold.

T1110 remains a candidate mapping for the intended behavior.
A real threshold-reaching positive test remains pending.

### T1059.001 - PowerShell

Three PowerShell process creation events containing
EncodedCommand arguments were identified.

The observed execution behavior supports this mapping.

### T1082 - System Information Discovery

Systeminfo and hostname executions were identified through
Sysmon process creation telemetry.

Terminal output confirmed system information retrieval.

## Coverage Statement

Three selected techniques across three tactics are addressed.

This represents limited behavior-based detection coverage,
not complete MITRE ATT&CK coverage or confirmed attacks.

## Official References

- https://attack.mitre.org/techniques/T1110/
- https://attack.mitre.org/techniques/T1059/001/
- https://attack.mitre.org/techniques/T1082/
