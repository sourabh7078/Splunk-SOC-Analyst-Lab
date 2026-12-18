# Day 18 - SOC Analyst Interview Questions

## Q1. What is brute force?

Brute force is an authentication attack involving repeated
credential guesses to gain unauthorized account access.

## Q2. What is password spraying?

Password spraying attempts one or a few common passwords
across multiple accounts.

## Q3. How do brute force and password spraying differ?

Traditional password guessing targets one account with
multiple password guesses. Password spraying targets
multiple accounts with fewer guesses per account.

## Q4. Which Windows event identifies failed logons?

Event ID 4625 identifies failed Windows logon attempts.

## Q5. Which event identifies successful logons?

Event ID 4624 identifies successful Windows logons.

## Q6. How do you detect brute force in Splunk?

Count failed authentication events grouped by source IP,
username and destination within a defined time window.

## Q7. How do you detect password spraying?

Count distinct targeted usernames using dc(user)
for each source and destination within a time window.

## Q8. What is distributed brute force?

Multiple sources generate authentication failures
against the same target account.

## Q9. What is threshold tuning?

Adjusting detection thresholds using historical activity
to balance detection coverage and false positives.

## Q10. What does 127.0.0.1 indicate?

It is an IPv4 loopback address. It does not identify
an external attacker.

## Q11. What is the purpose of bin in SPL?

The bin command groups timestamps into fixed intervals
for time-based event aggregation.

## Q12. How did you validate your detections?

I analyzed actual Windows authentication logs and used
synthetic events to test positive detection logic.

## Q13. How did you verify scheduled alert execution?

I searched Splunk internal scheduler logs and verified
execution status, runtime and result counts.

## Q14. How did you verify alert firing?

I used Splunk fired-alert REST endpoints to verify
the triggered alert count and severity.

## Q15. What are common false positives?

Incorrect passwords, expired credentials, cached
credentials, service account failures and maintenance.

## Q16. What are the MITRE ATT&CK technique IDs?

T1110.001 is Password Guessing.
T1110.003 is Password Spraying.

## Q17. How would you investigate a successful login
following repeated authentication failures?

Correlate the account, source, destination and timestamps.
Review subsequent process execution, privileges and
network activity before determining compromise.

## Q18. What are your detection limitations?

Limited historical data, fixed time windows, incomplete
source attribution and synthetic-only positive testing.

## Q19. How did you disable your temporary alert?

I used an authenticated Splunk REST API POST request
with disabled=1 and verified the final configuration.

## Q20. Explain your Day 18 project.

I developed threshold-based authentication detections
in Splunk Enterprise using Windows Security logs.
I implemented brute force, password spraying and
distributed brute force searches, analyzed a seven-day
baseline, configured scheduled monitoring and validated
synthetic alert firing using scheduler logs and REST APIs.
