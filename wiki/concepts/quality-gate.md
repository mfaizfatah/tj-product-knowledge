---
title: Governance, Quality Gates & Traceability
type: concept
tags: [governance, quality-gate, traceability, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Governance, Quality Gates & Traceability

Controls that gate every event, feature, and release on the [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Governance principles

Clear owner (every event/feature has a PIC), role-based access (no unnecessary mixing), publish readiness (no publish with incomplete required data), operational fallback (event day must survive QR/WA/network failure), auditability, data minimization, scope discipline (no LMS/tahsin creep into MVP).

## Event publish quality gate

Required before publish: complete title, public-ready description, program/unit selected, series/kegiatan selected, valid date/time, event mode selected, registration rule set, publish schedule set (if scheduled), landing preview checked, audit log active. Conditional: location/online link, offline quota, payment/infaq/HTM rule. Recommended: speaker/MC info, support contact, notification template.

**Publish blockers:** empty title, invalid date/time, no event mode, offline event with no location, online event with no access instructions, missing quota for offline/hybrid, payment required but no payment instructions, missing registration rule, cancelled/postponed status, invalid `publish_at`.

This gate operationalizes the completeness standard in [Event Lifecycle](event-lifecycle.md).

## Other stage gates

- **Registration gate:** form tested, duplicate check tested, quota/waitinglist logic tested, ticket generation tested, support lookup tested.
- **Event day gate:** scanner ready and logged in, backup device recommended, manual-override SOP understood, participant lookup works, failed WA/email list checked, MC/speaker brief sent, rundown available.
- **Post-event gate:** attendance finalized, feedback sent, materials linked, recap drafted, event marked completed then archived, report exported/reviewed.
- **Release gate:** acceptance criteria passed, role access tested, error states tested, mobile view tested, audit/notification logs verified, SOP updated if operations changed, traceability matrix updated, rollback/manual fallback exists.

## Change governance levels

| Level | Examples | Approval |
|---|---|---|
| Minor | Copy/wording, visual tweaks | Admin/Product Owner |
| Medium | New dashboard filter, new registration field, new payment note field | Product Owner + relevant role owner |
| Major | Full TQC tahsin, LMS, subscription/payment automation, role model change, lifecycle change | Owner + Product + Tech Lead + docs update |

## Risk & mitigation gate (pre-feature/change)

Risk register reviewed for major changes; TQC boundary reviewed for any TQC-related change; fallback defined for WA/email/scanner/payment failure; privacy/PII exposure reviewed per role; incident owner/escalation path clear; cost/scaling trigger checked before adding infrastructure.

## Traceability matrix (how decisions connect to code)

Every decision (DEC-xxx) traces to source documents, related features, dev impact, and QA/SOP impact — e.g. DEC-006 (schedule publish is MVP) → feature F-002 → `publish_at`/scheduler/status implementation → publish-gate testing, all marked "Locked."

Every feature (F-001–F-026) traces to source docs, a diagram, API impact, UI impact, and required acceptance-criteria/quality-gate evidence.

**Rule of thumb for dev tickets:** each should reference one decision ID, one feature ID, one source document, one acceptance-criteria set, and one QA/test evidence item.

**Change impact matrix (selected):**

| Change | Impact | Notes |
|---|---|---|
| Add new registration field | Medium | Check data minimization |
| Add new event status | High | Impacts backend/frontend/SOP |
| Add payment gateway | High | Not MVP unless approved |
| Add full TQC tahsin module | Very High | Major scope change |
| Add notes feature | Medium | Year 2 recommended |
| Add PWA/mobile | High | Year 3 target |
| Change role access | High | Security impact |

## Related

- [Event Lifecycle](event-lifecycle.md)
- [Feature Baseline](feature-baseline.md)
- [RBAC & Privacy Rules](rbac-privacy.md)
- [Risk Register](risk-register.md)
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) — locked decisions DEC-001–010
