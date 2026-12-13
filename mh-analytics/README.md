# MH Analytics

**PRJ-002 · Mubarik Hassan · Technical Case Study v1.0 · 13 December 2026**

**Secure Web Analytics & Serverless Architecture**  
Independent cybersecurity project · Application v1.1 · Published

A production-deployed portfolio analytics platform with granular engagement reporting, authenticated analytics, automated retention and serverless cloud infrastructure.

## Objectives and architecture

The project provides first-party reporting of acquisition, audience, section visibility and portfolio interactions. A browser tracker sends bounded events to a Cloudflare Worker, which validates each request and writes to D1. The authenticated dashboard reads filtered aggregates and generates CSV exports in the browser. Separate test and production resources keep synthetic fixtures out of production.

![System architecture](diagrams/architecture.png)

## Security and privacy

- Bearer-protected reporting, an encrypted Worker secret and bound SQL.
- Canonical browser-origin validation, request and rate limits, approved identifiers and event deduplication.
- Default-on analytics with persistent footer opt-out, Global Privacy Control and Do Not Track. The first event can precede discovery of the opt-out.
- Coarse event fields, scheduled 90-day deletion and a documented migration and recovery procedure.

Version 1.1 added classified acquisition, content reach, named interactions, time and scroll estimates, and previous-period comparisons. An additive migration kept original records accessible and retained broad historical interactions as legacy.

Session counts approximate browser-tab activity. Referrals can be unavailable or ambiguous, origin checks are not browser authentication, and the free tier imposes shared limits. The project uses OWASP and NIST guidance as design references.

## Deliverables

- [Technical case study (PDF)](report/MH-Analytics-Case-Study.pdf)
- [Architecture diagrams](diagrams/)
- [Sanitized dashboard evidence and testing notes](evidence/)
- [Security control assessment](assessments/security-controls.md)
- [Risk register](assessments/risk-register.md)
- [References](documentation/references.md)
- [Changelog](CHANGELOG.md)

Mubarik Hassan defined requirements, made design decisions, oversaw implementation and validation, and approved deployment. An AI coding assistant supported implementation, testing, deployment operations and publication preparation. The application source remains private.
