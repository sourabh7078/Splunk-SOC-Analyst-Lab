# Day 20 - Result Note

Date: 26 December 2026

## Observations

| Metric | Observed Result |
|---|---:|
| Latest outbound process search | 14684 |
| Protocol search total | 14640 |
| TCP events | 4868 |
| UDP events | 9772 |
| Top destination IP events | 4557 |
| DNS port 53 events | 5967 |
| Port 443 events | 5532 |
| Outbound UDP 137-related port count | 1410 |
| Chrome events | 5774 |
| System unique destinations | 472 |
| Unmatched process GUID groups | 40 |
| Kali network-related keyword matches | 225 |
| Ubuntu network-related keyword matches | 65 |

## Result

Successfully correlated PowerShell process creation and network activity using hostname and ProcessGuid.

The observed traffic includes browser activity, VPN traffic, DNS, multicast discovery and Splunk communications.

Counts represent separate search snapshots and should not be treated as one synchronized dataset.
