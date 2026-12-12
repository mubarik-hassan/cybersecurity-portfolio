# Active Directory Threat Emulation & Detection Engineering

**PRJ-001 | Mubarik Hassan | Version 1.0 | 11 December 2026**

A controlled three-VM Active Directory laboratory used to investigate five ATT&CK techniques through Windows telemetry, Splunk and Velociraptor.

![Lab architecture](diagrams/lab-architecture.png)

## Findings

| Technique | Event IDs | Observed outcome | Defensive recommendation |
|---|---|---|---|
| T1059.001 PowerShell | 4104, 1 | Local 4104 and centralized Sysmon 1 PowerShell process observed. | Review script content and context; tune script-block logging. |
| T1053.005 Scheduled task | 106, 1 | Two task registrations corroborated by centralized Sysmon 1; cleanup recorded. | Baseline approved tasks; investigate unexpected registrations and actions. |
| T1105 Ingress tool transfer | 3, 11 | Benign file transfer verified; network and file events observed. Velociraptor collection completed. | Correlate network and file activity; validate collection output. |
| T1558.003 Kerberoasting | 4769 | Service ticket activity and RC4 (0x17) observed. | Prefer managed service accounts, strong secrets and supported AES configurations. |
| T1558.004 AS-REP Roasting | 4768 | Preauthentication type 0 and RC4 observed; preauthentication requirement restored. | Require preauthentication except documented exceptions; review account settings. |

## Deliverables

- [Technical case study](report/technical-case-study.pdf)
- [Detection coverage](documentation/detection-coverage.md)
- [External references](documentation/references.md)
- [Selected evidence](evidence/)

The investigations demonstrate endpoint and identity telemetry visibility through centralized analysis. Credential-derived material is excluded.
