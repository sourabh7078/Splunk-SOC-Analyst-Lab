# Day 17 - SOC Analyst Interview Questions and Answers

## Q1. How do you investigate repeated failed logons in Splunk?
I search Windows Security Event ID 4625 and aggregate
failed logons by username, hostname, source IP, logon type
and time window. I examine failure codes and correlate
failures with successful logons using Event ID 4624.

## Q2. What is Event ID 4624?
It represents a successful Windows logon.

## Q3. What is Event ID 4625?
It represents a failed Windows logon attempt.

## Q4. What is the difference between Logon Types 2, 3 and 5?
- Type 2: Interactive logon
- Type 3: Network logon
- Type 5: Service logon

## Q5. What is Logon Type 11?
Cached Interactive authentication using cached credentials.

## Q6. What does 0xC000006A mean?
Incorrect password.

## Q7. What does 127.0.0.1 represent?
IPv4 loopback address representing the local computer.

## Q8. What is the difference between stats and streamstats?
stats summarizes events into aggregated results.
streamstats calculates running statistics across ordered events.

## Q9. What is the purpose of bin in SPL?
It groups timestamps into fixed time intervals for analysis.

## Q10. What is the purpose of rex?
It extracts fields using regular expressions.

## Q11. What did you detect in your practical lab?
Four failed interactive logons targeting the HACKER account,
followed by a successful logon 20.440 seconds after the last failure.

## Q12. Does repeated failure followed by success confirm compromise?
No. Additional investigation and user activity validation
are required to confirm malicious activity.

## Q13. How do you calculate authentication failure rate?
Failure Rate = Failed Logons / Total Logons * 100

## Q14. How do you troubleshoot a search returning zero results?
Validate the index, source, sourcetype, time range,
log ingestion and field extraction.

## Q15. Which MITRE ATT&CK technique relates to password guessing?
T1110.001 - Password Guessing, under Credential Access.

## Q16. How do you reduce authentication detection false positives?
Establish authentication baselines, review logon context,
validate legitimate activity and tune detection thresholds.
