# Day 16 - SOC Analyst Interview Questions

## Q1. What is a sourcetype?
A sourcetype is metadata that identifies the format or
structure of incoming data in Splunk.

## Q2. What is field extraction?
Field extraction converts meaningful information from raw
events into named and searchable fields.

## Q3. What is the difference between rex and spath?
rex uses regular expressions, while spath extracts
information from structured XML and JSON data.

## Q4. What is a field alias?
A field alias provides an additional name for an existing
field without removing the original field.

## Q5. What is a calculated field?
A calculated field generates a field value using an eval
expression during search-time processing.

## Q6. What is event line breaking?
It is the process of identifying boundaries between
individual events in incoming data.

## Q7. What is props.conf?
It defines parsing, field extraction, field aliases,
calculated fields and transformation references.

## Q8. What is transforms.conf?
It defines reusable field extraction and transformation rules.

## Q9. What is the difference between REPORT and EXTRACT?
REPORT references extraction rules in transforms.conf.
EXTRACT defines inline regular expression extraction.

## Q10. What is btool?
A Splunk CLI utility used to inspect merged configuration
settings and troubleshoot configuration precedence.

## Q11. What is CIM?
Common Information Model is a standardized framework
for normalizing fields and categorizing data.

## Q12. Why does CIM matter?
It enables consistent searches, reusable security detections
and correlation across different log sources.

## Q13. What are event types and tags?
Event types classify events using reusable search definitions.
Tags provide meaningful labels for field-value pairs.

## Q14. What is tstats?
A statistical search command that operates on indexed
fields and supported data models.

## Q15. Does installing CIM automatically normalize logs?
No. Appropriate field mappings, tags and data model
constraints must be configured and validated.

## Q16. Explain your Day 16 practical experience.
I implemented permanent search-time field extraction,
configured aliases and calculated fields, installed CIM,
created event types and tags, and validated the Network
Traffic data model using tstats. The final search reported
13035 events and displayed 20 statistics rows.
