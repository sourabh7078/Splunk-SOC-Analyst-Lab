# Day 16 - Parsing, Field Extraction and CIM

## Objective

Understand Splunk parsing, field extraction, field aliases,
calculated fields, configuration precedence and CIM normalization.

## Lab Environment

- SIEM: Splunk Enterprise
- Server: Ubuntu
- Endpoint: Windows 11
- Log Source: Microsoft Windows Sysmon
- Index: soc_lab
- CIM Add-on: Splunk_SA_CIM

## Practical Activities Completed

1. Inspected raw XML events and metadata.
2. Extracted fields using rex and spath.
3. Verified existing fields using fieldsummary.
4. Configured permanent field aliases.
5. Configured and verified calculated fields.
6. Validated event boundaries using 1000 sample events.
7. Inspected props.conf and transforms.conf.
8. Verified configuration precedence using btool.
9. Installed Splunk CIM Add-on using CLI.
10. Verified 27 CIM data models.
11. Configured permanent REPORT-based field extraction.
12. Created Sysmon network event type.
13. Configured network and communicate tags.
14. Validated Network Traffic data model using tstats.

## CIM Field Mapping

| Original Field | Normalized Field |
|---|---|
| Image | process_path |
| Executable Name | process_name |
| SourceIp | src |
| DestinationIp | dest |
| SourcePort | src_port |
| DestinationPort | dest_port |
| Protocol | transport |

## Actual Results

- Event boundary sample: 1000 events
- XML opening tags per sampled event: 1
- Available CIM data models: 27
- Permanent network field extraction: Successful
- Event type: day16_sysmon_network
- Tags: network, communicate
- Data model: Network_Traffic.All_Traffic
- Final search event count: 13035
- Final statistics rows: 20

## Troubleshooting Performed

- Resolved incorrect field alias mapping.
- Verified existing calculated field after duplicate error.
- Identified private user configuration context using btool.
- Resolved duplicate REPORT configuration.
- Refreshed Splunk configuration to activate extraction.
- Resolved missing tags after moving the event type.
- Verified normalized data through CIM tstats search.

## SOC Analyst Observations

- Port 53 traffic was prominent in the network results.
- Port 9997 traffic was consistent with Splunk forwarding.
- Port 8089 traffic was consistent with Splunk management.
- Port 443 traffic was observed over TCP and UDP.
- Port numbers alone do not establish malicious activity.

## Limitations

- Full CIM compliance was not tested.
- Global knowledge object sharing was not validated.
- Endpoint data model mapping remains unverified.
- Data model acceleration was not tested.
- Configuration files are documented copies of lab settings.

## Conclusion

Successfully implemented search-time field extraction,
field normalization, event classification and CIM Network
Traffic data model validation in the current lab search context.

Technical Practical Status: COMPLETED
