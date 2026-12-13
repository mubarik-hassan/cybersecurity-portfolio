# Risk register

Qualitative project judgments based on the application and deployment reviewed.

| ID | Risk | Initial | Implemented treatment | Residual | Remaining exposure |
| --- | --- | --- | --- | --- | --- |
| R1 | Administrator token disclosure | High | Encrypted secret, HTTPS, memory-only handling and rotation procedure | Medium | Replay remains possible until rotation. |
| R2 | Fabricated or excessive events | High | Origin gate, bounded format, native limiter, deduplication and kill switch | Medium | Distributed sources and new identifiers can pass browser-origin checks. |
| R3 | Unexpected visitor measurement | High | Footer disclosure and opt-out, GPC/DNT, minimized fields, retention | Medium | The first event can precede a visitor noticing the footer. |
| R4 | Migration or rollback error | High | Time Travel recovery point, additive migration, historical row check, ordered rollback | Medium | Restoring can discard post-bookmark writes. The older dashboard may misclassify new rows. |
| R5 | Cross-environment contamination | Medium | Separate Workers, D1 bindings and synthetic test workflow | Low | An operator can still target the wrong environment. |
| R6 | Incomplete or biased reports | Medium | Honest source labels, sample denominators and retention-aware comparisons | Medium | Opt-outs, blocked requests, VPNs and sampled time limit coverage. |
| R7 | Free-tier quota exhaustion | Medium | Request and batch bounds, indexed ranges and capped breakdowns | Medium | Ingestion or reporting can fail until quota resets. |
