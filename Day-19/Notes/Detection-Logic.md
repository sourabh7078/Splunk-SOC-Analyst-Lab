# Detection Logic

## 1. PowerShell Script Block Logging
Event ID 4104 records PowerShell script block content.

## 2. Windows Process Creation
Security Event ID 4688 records newly created processes.
Command-line auditing provides additional context.

## 3. Sysmon Process Creation
Sysmon Event ID 1 provides process image, command line,
parent process, hashes and process identifiers.

## 4. Encoded Command Detection
Identify PowerShell processes containing indicators:
- EncodedCommand
- enc
- ec

These indicators require contextual investigation.

## 5. Parent-Child Detection
Monitor PowerShell launched by:
- cmd.exe
- winword.exe
- excel.exe
- outlook.exe
- powerpnt.exe
- wscript.exe
- cscript.exe
- mshta.exe

## 6. Field Extraction
Search-time rex commands extract missing fields from
raw Windows XML events.

## 7. Multi-Source Correlation
Normalize Security hexadecimal process IDs to decimal.
Correlate Sysmon 1, Security 4688 and PowerShell 4104
using host, PID, timestamps and command evidence.

## 8. False Positive Considerations
- Authorized administration
- Software deployment
- Automation scripts
- Scheduled tasks
- Security testing

## 9. Detection Limitations
Encoded commands are not inherently malicious.
The tested patterns are not exhaustive.
Permanent field extraction was not configured.
PID-only grouping is insufficient for production use.
