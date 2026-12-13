# Security control assessment

| Control | Mechanism | Supporting evidence | Limitation |
| --- | --- | --- | --- |
| Administrator access | Encrypted Worker secret and bearer check for report and database health APIs | Local positive and negative tests; signed-in production report; live anonymous 401 | Possession grants report access; no per-user roles or MFA on the dashboard itself. |
| Ingestion boundary | Canonical browser origin, collection switch, GPC/DNT and bounded schema | Worker tests and isolated deployment checks; live permitted preflight | Origin is forgeable by non-browser clients. It is not authentication. |
| Abuse and deduplication | Native 30 requests / 60 seconds; keyed event conflict handling | Isolated burst produced 429; repeated batch retained one row per fixture kind | Counters are location-scoped. Distributed or fresh-ID traffic can still distort reports. |
| Data minimization | Approved section, action and campaign identifiers; coarse browser data and country | Source review and isolated invalid identifier rejection | Time, referrer and a pseudonymous session ID can still reveal patterns. |
| Retention and migration | 90-day scheduled deletion; additive fields and recovery bookmark | Isolated scheduled expiry preserved recent rows; original production rows verified retained | Deletion runs daily. Recoverable snapshots have their own platform window. |
| Deployment and isolation | Separate test Worker and D1 database; ordered application rollback | Isolated fixtures and real production interaction observed; rollback documented | The rollback procedure was documented, not executed against live traffic. |

Design context: OWASP API2 and API4 (2023), NIST CSF 2.0 PR.AA, PR.DS, PR.PS and RC.RP. These are reference mappings without a claim of conformance.
