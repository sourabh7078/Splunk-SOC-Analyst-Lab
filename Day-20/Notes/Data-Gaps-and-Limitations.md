# Day 20 - Data Gaps and Limitations

## 1. Missing Process Creation Records

40 host and ProcessGuid groups had network events without corresponding process creation events in the selected search window.

Possible explanations include long-running processes, search-window boundaries, filtering and collection gaps.

## 2. Splunk Rawdata Read Errors

Splunk reported possible rawdata corruption in a soc_lab bucket.

The root cause remains unverified. Search results may be incomplete.

## 3. Linux Telemetry Coverage

Linux journal and syslog keyword searches returned network-related messages, including Docker network activity.

These records do not establish complete process-to-network connection visibility.

## 4. Field Extraction

Sysmon XML fields were extracted using search-time rex commands.

Permanent field extraction configuration has not been validated.

## 5. Search Time Consistency

Searches were executed at different times. Event counts therefore represent separate snapshots.

## 6. Outstanding Deliverables

- Combined dashboard deployment verification
- Dashboard XML export
- CSV evidence exports
- Bucket health investigation

## Conclusion

A missing event is not proof that activity did not occur.
