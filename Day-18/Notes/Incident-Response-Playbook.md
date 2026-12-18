# Authentication Attack Incident Response Playbook

## Detection

- Windows Security Event ID 4625.
- Repeated authentication failures.
- Multiple targeted users.
- Multiple sources targeting one account.

## MITRE ATT&CK

- T1110: Brute Force
- T1110.001: Password Guessing
- T1110.003: Password Spraying

## Initial Triage

1. Identify source IP and destination host.
2. Identify targeted username and account privileges.
3. Review failure count and detection window.
4. Review LogonType, Status and SubStatus.
5. Distinguish loopback, missing and remote source IPs.

## Investigation

- Event 4624: Successful logon.
- Event 4625: Failed logon.
- Event 4740: Account lockout.
- Event 4672: Special privileges assigned.
- Event 4720: User account creation.
- Correlate account, host, source and timestamps.
- Review endpoint and network telemetry.

## False Positive Risks

- Incorrect password entry.
- Expired passwords.
- Cached credentials.
- Misconfigured service accounts.
- Shared VPN or proxy addresses.
- Approved administrator maintenance.
- Authorized security testing.

## Severity

| Condition | Severity |
|---|---|
| 1-2 failures | Informational |
| 3-9 failures | Low |
| 10-19 failures | Medium |
| 20+ failures | High |
| 5+ targeted users | High |
| 5+ sources and 10+ failures | High |

## Containment

After validation and appropriate approval:

- Restrict confirmed malicious source addresses.
- Disable confirmed compromised accounts.
- Revoke suspicious active sessions.
- Reset compromised credentials.
- Review MFA and account access policies.
- Isolate affected endpoints when justified.

## Recovery

- Restore legitimate account access.
- Verify credential changes.
- Monitor subsequent authentication activity.
- Document corrective actions.

## Incident Closure

Record the timeline, affected assets, evidence,
severity, investigation findings and response actions.

Synthetic test alerts require no containment.
