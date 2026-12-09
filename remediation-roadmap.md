# Remediation Roadmap
> CareStream needs a SOC 2 Type II report in 4 months.
> Most of the controls it would test don't exist yet.
> This roadmap bridges that gap honestly.

---

## Table of Contents
- [Executive Summary](#executive-summary)
- [The Timeline Problem](#the-timeline-problem)
- [Prioritization Framework](#prioritization-framework)
- [Phase 1 — Immediate Actions](#phase-1--immediate-actions)
- [Phase 2 — Observation Period Foundation](#phase-2--observation-period-foundation)
- [Phase 3 — Sustained Compliance](#phase-3--sustained-compliance)
- [Full Remediation Table](#full-remediation-table)
- [Contact](#contact)

---

## Executive Summary

CareStream has 29 findings requiring remediation across SOC 2
and HIPAA. The critical constraint is timeline: contract renewals
require a SOC 2 Type II report in 4 months, but Type II tests
controls over a period of time, and most of those controls still
have to be built.

This roadmap addresses both the compliance gaps and the timeline
gap — with a bridge strategy that protects contract renewals
while the Type II test period runs.

**Remediation summary:**

| Phase | Timeline | Findings | Focus |
|-------|---------|---------|-------|
| Phase 1 — Immediate | 0–30 days | 11 critical | Stop the bleeding + bridge strategy |
| Phase 2 — Observation foundation | 31–90 days | 12 high | Build controls that will be observed |
| Phase 3 — Sustained compliance | 91–180 days | 6 moderate | Formalize and verify |

---

## The Timeline Problem

**The honest answer to CareStream's timeline constraint:**

| Step | Timeline |
|------|---------|
| Contract renewal deadline | Month 4 |
| Build and fix the controls | Months 1–3 |
| Type II test (observation) period — 3 months | Months 4–6 |
| Type II report | Around month 7 |

**CareStream cannot realistically produce a SOC 2 Type II report
in 4 months.**

A Type II report tests whether controls kept working over a
period of time. The AICPA does not set a fixed minimum period,
but 3 months is the shortest typically seen, and the clock only
helps once the controls are in place. Starting it earlier would
mean the auditor testing controls that don't exist yet.

**The bridge strategy:**

| Action | Purpose | Timeline |
|--------|---------|---------|
| Engage SOC 2 auditor now | Agree scope, test period and dates | Month 1 |
| Remediate critical and high findings | Controls must exist before they can be tested | Months 1–3 |
| Obtain SOC 2 Type I report | Shows controls are designed correctly at a point in time | Month 4 |
| Offer Type I report to renewal customers | A bridge while Type II is tested, if customers agree | Month 4 |
| Run the 3-month Type II test period | Evidence that controls keep working | Months 4–6 |
| Receive SOC 2 Type II report | Full report for customers | Around month 7 |

**The conversation with hospital customers:**
CareStream should proactively communicate this timeline to
contract renewal customers now — not at month 4. A customer
who understands the SOC 2 timeline constraint and receives
a Type I report on schedule is far more likely to grant a
bridge extension than a customer surprised by a delay.

---

## Prioritization Framework

**Three criteria drive sequencing:**

| Criterion | Definition |
|-----------|-----------|
| Bridge strategy support | Actions that enable the Type I report in 4 months — highest priority |
| Clinical workflow impact | Controls designed with clinical staff before implementation |
| Effort vs. impact | Low effort + high impact addressed first |

---

## Phase 1 — Immediate Actions
### 0–30 Days

**11 critical findings, all to be closed well before the Type I
report and the Type II test period.**

| # | Finding | Owner | Effort | Frameworks closed |
|---|---------|-------|--------|------------------|
| 1 | Implement formal offboarding — immediate access revocation on termination | HR + Engineering | Low | SOC 2 CC6, HIPAA Administrative |
| 2 | Complete a HIPAA breach risk assessment of the former employee's access — get legal advice on notifying the affected hospital | Privacy Officer + Legal | Low | HIPAA Breach Notification, SOC 2 CC7 |
| 3 | Engage SOC 2 auditor — begin scoping | CEO + GRC | Low | SOC 2 — audit readiness |
| 4 | Implement context-aware session management — design with clinical staff | Engineering + CMO | High | SOC 2 CC6, HIPAA Technical |
| 5 | Confirm and sign BAAs with hospital customers and AWS; check whether any EHR vendor handles PHI on CareStream's behalf | Legal + Privacy Officer | Low | HIPAA Administrative |
| 6 | Formally assess FHIR integrations — Epic, Cerner, Allscripts | Head of Engineering | Medium | SOC 2 CC9, C1 |
| 7 | Establish security roles and responsibilities | CEO + CTO | Low | SOC 2 CC1, HIPAA Administrative |
| 8 | Launch security awareness training — clinical workflow focused | Privacy Officer + HR | Medium | SOC 2 CC1, HIPAA Administrative |
| 9 | Implement formal access review process | GRC + Engineering | Medium | SOC 2 CC6, HIPAA Administrative |
| 10 | Establish incident response plan | CTO + Legal | Medium | SOC 2 CC7, HIPAA Administrative |
| 11 | Define and document security policies | CTO + Privacy Officer | Medium | SOC 2 CC1, HIPAA Administrative |

**Note on Finding 2 — breach risk assessment:**
Under HIPAA, access that was not permitted is presumed to be a
breach unless a documented four-factor risk assessment shows a
low probability that PHI was compromised: what information was
involved, who had access, whether it was actually viewed or
taken, and how far the risk was reduced. As a business associate,
CareStream must tell the affected hospital about a breach within
60 days of discovering it. That window has long passed, so this
needs legal advice now.

**Note on Finding 4 — session management:**
This is the highest-effort critical finding and the most
important to get right. Implement this with clinical staff
involvement — not without it. A poorly designed session
control that clinical staff disable is worse than no control
at all because it creates false assurance of compliance.

**Note on Finding 1 — offboarding:**
This is the lowest-effort critical finding and should be
completed in week 1. The terminated employee incident from
14 months ago is an open wound in this assessment. Close it
immediately — the auditor will look for it first.

---

## Phase 2 — Observation Period Foundation
### 31–90 Days

**12 high-priority findings. These controls must be in place
and operating consistently throughout the observation period.**

| # | Finding | Owner | Effort | Frameworks closed |
|---|---------|-------|--------|------------------|
| 12 | Implement privileged access management | Engineering | Medium | SOC 2 CC6, HIPAA Technical |
| 13 | Establish vulnerability management program | Engineering | Medium | SOC 2 CC7, HIPAA Administrative |
| 14 | Implement formal change management process | CTO + Engineering | High | SOC 2 CC8, HIPAA Administrative |
| 15 | Establish and test disaster recovery plan | CTO | High | SOC 2 A1, HIPAA Administrative |
| 16 | Implement audit log review process | GRC Analyst | Medium | SOC 2 CC7, HIPAA Technical |
| 17 | Establish data retention and disposal policy | Privacy Officer + Legal | Low | SOC 2 C1, HIPAA Technical |
| 18 | Implement minimum necessary access controls | Engineering + CMO | Medium | SOC 2 CC6, HIPAA Technical |
| 19 | Establish privacy notice and consent process | Privacy Officer | Medium | SOC 2 Privacy TSC, HIPAA Privacy |
| 20 | Implement formal background screening | HR | Low | SOC 2 CC1, HIPAA Administrative |
| 21 | Establish vendor risk management program | GRC + Legal | Medium | SOC 2 CC9, HIPAA Administrative |
| 22 | Implement endpoint security policy | CTO | Low | SOC 2 CC6, HIPAA Physical |
| 23 | Establish formal capacity planning process | Engineering | Low | SOC 2 A1 |

**Clinical workflow note on Finding 18:**
Minimum necessary access in a clinical environment requires
careful role mapping with clinical staff — not just IT. The
CMO must be involved in defining what access each clinical
role actually requires to deliver care. Over-restriction
creates workarounds. Under-restriction violates HIPAA.

---

## Phase 3 — Sustained Compliance
### 91–180 Days

**6 moderate findings that continue into the test period and
support sustained compliance.** Any control the auditor will test
must be in place before month 4, so build basic versions of
monitoring and alerting, emergency access and data subject rights
by month 3 and mature them afterward.

| # | Finding | Owner | Effort | Frameworks closed |
|---|---------|-------|--------|------------------|
| 24 | Implement security monitoring and alerting | Engineering | High | SOC 2 CC4, CC7 |
| 25 | Establish internal audit function | GRC Analyst | Medium | SOC 2 CC4 |
| 26 | Define and document emergency access procedures | CTO + CMO | Low | SOC 2 CC6, HIPAA Technical |
| 27 | Implement data subject rights process | Privacy Officer | Medium | SOC 2 Privacy TSC, HIPAA Privacy |
| 28 | Establish formal SLA and uptime commitments | CEO + Engineering | Low | SOC 2 A1 |
| 29 | Implement geographic redundancy — second AWS region | Engineering | High | SOC 2 A1 |

---

## Full Remediation Table

**All 29 findings — sortable by phase, owner, and framework:**

| # | Finding | Phase | Owner | Rating | SOC 2 | HIPAA |
|---|---------|-------|-------|--------|-------|-------|
| 1 | Formal offboarding process | 1 | HR + Eng | Critical | CC6 | Administrative |
| 2 | Breach risk assessment — former employee access | 1 | PO + Legal | Critical | CC7 | Breach Notification |
| 3 | Engage SOC 2 auditor | 1 | CEO + GRC | Critical | — | — |
| 4 | Context-aware session management | 1 | Eng + CMO | Critical | CC6 | Technical |
| 5 | BAAs with hospital customers and AWS | 1 | Legal + PO | Critical | CC9 | Administrative |
| 6 | FHIR integration assessment | 1 | Head of Eng | Critical | CC9, C1 | Administrative |
| 7 | Security roles and responsibilities | 1 | CEO + CTO | Critical | CC1 | Administrative |
| 8 | Security awareness training | 1 | PO + HR | Critical | CC1 | Administrative |
| 9 | Formal access review process | 1 | GRC + Eng | Critical | CC6 | Administrative |
| 10 | Incident response plan | 1 | CTO + Legal | Critical | CC7 | Administrative |
| 11 | Security policies | 1 | CTO + PO | Critical | CC1 | Administrative |
| 12 | Privileged access management | 2 | Engineering | High | CC6 | Technical |
| 13 | Vulnerability management | 2 | Engineering | High | CC7 | Administrative |
| 14 | Change management process | 2 | CTO + Eng | High | CC8 | Administrative |
| 15 | Disaster recovery plan | 2 | CTO | High | A1 | Administrative |
| 16 | Audit log review process | 2 | GRC | High | CC7 | Technical |
| 17 | Data retention and disposal | 2 | PO + Legal | High | C1 | Technical |
| 18 | Minimum necessary access | 2 | Eng + CMO | High | CC6 | Technical |
| 19 | Privacy notice and consent | 2 | PO | High | Privacy | Privacy |
| 20 | Background screening | 2 | HR | High | CC1 | Administrative |
| 21 | Vendor risk management | 2 | GRC + Legal | High | CC9 | Administrative |
| 22 | Endpoint security policy | 2 | CTO | High | CC6 | Physical |
| 23 | Capacity planning process | 2 | Engineering | High | A1 | — |
| 24 | Security monitoring and alerting | 3 | Engineering | Moderate | CC4, CC7 | — |
| 25 | Internal audit function | 3 | GRC | Moderate | CC4 | — |
| 26 | Emergency access procedures | 3 | CTO + CMO | Moderate | CC6 | Technical |
| 27 | Data subject rights process | 3 | PO | Moderate | Privacy | Privacy |
| 28 | SLA and uptime commitments | 3 | CEO + Eng | Moderate | A1 | — |
| 29 | Geographic redundancy | 3 | Engineering | Moderate | A1 | — |

*PO = Privacy Officer*

---

## Contact

**Dara Thomas** — GRC Analyst & Consultant | Human-Centered Risk & Compliance

[LinkedIn](https://www.linkedin.com/in/darafthomas/) · dara.thomas.grc@gmail.com · [GitHub Portfolio](https://github.com/DaraStaysCurious)

---

*Part of the [grc-carestream-soc2](README.md) repository.*
*Next: [executive-summary.md](executive-summary.md)*
