---
title: Governance, Quality Gates & Traceability
type: concept
tags: [governance, quality-gate, traceability, terang-jakarta]
updated: 2026-08-17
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

## Contract governance (2026-08-17 addition)

Behavior-changing work is routed through a formal contract chain — see [RBAC & Privacy Rules](rbac-privacy.md#cross-repository-ownership--development-authority) for the full workflow diagram. In short: Product locks a canonical decision, it gets an exact accepted Contract version (`CTR-*`, e.g. `CTR-PAY-001` for payment), Backend/Frontend implement against the accepted contract, and evidence gets pinned before release. Every new menu/actor/payment method/waitlist rule/Class-Run semantic/group-booking capability/Session-change rule is expected to update, at minimum: the ALL-IN summary, the relevant `docs/master/` doc, the relevant `features/*.md`, the exact contract supplement/registry, the Backend coordination/OpenAPI proposal, the Frontend screen/error/E2E mapping, the operational SOP, and the QA/evidence gate. A change isn't complete if it only touched a UI prompt or one feature file.

Cross-cutting completeness standard for any actor/menu (echoes the mandatory menu coverage in [Actors & Roles](../entities/actors-roles.md)): actor+scope → menu/screen → actions → state profile → semantic errors → data boundary → audit/recovery → test → escalation.

Shared exception/recovery families every flow evaluates the relevant subset of: `AUTH/SCOPE`, `VALIDATION`, `BUSINESS CONFLICT`, `CAPACITY/INVENTORY/SEAT/WAITLIST`, `SESSION CHANGE/RESCHEDULE/CANCELLATION`, `PAYMENT/PROVIDER/REFUND/SETTLEMENT`, `NETWORK/OFFLINE/SYNC`, `STALE DATA/CONCURRENCY`, `OUTCOME UNKNOWN/IDEMPOTENCY`, `ASYNC JOB`, `PRIVACY/REDACTION`, `ARCHIVE/LIFECYCLE`, `INCIDENT/DEGRADED SERVICE`. For important mutations, a timeout is never immediately read as "failed" — it becomes `OUTCOME_UNKNOWN` followed by a re-fetch/reconcile, not a retry-and-hope.

**Acceptance summary highlights** (selected, not exhaustive — see [source](../sources/2026-07-31-master-business-architecture.md) for the full checklist): registration never oversells at the agreed concurrency target; retry/idempotent recovery never creates duplicate registration/ticket/payment; ticket/payment/waitinglist/confirmation/mode-change/reschedule/refund/attendance are never collapsed into one monolithic status; payment/scanner issues become a trackable case, not a stopper; capacity/price/eligibility changes after a ticket/attempt exists are never silently retroactive — historical snapshot/audit is preserved; `payment_status` and `refund_adjustment_status` stay orthogonal; paid `FULL_SERIES`/`MIXED` guarantees use one logical package-reservation deadline (no half-confirmed package); waitinglist has authoritative priority, atomic offer hold, offer expiry, promotion, and payment reconciliation.

**Current safety defaults** this gate enforces unless a governed contract change says otherwise: see [Terang Jakarta Digital Platform — Current safety defaults](../entities/terang-jakarta-digital-platform.md#current-safety-defaults-2026-08-17) (`REQUIRED_SESSION_CAPACITY_POLICY`, waitlist priority/re-entry policy, group booking/transfer/resale/cash-on-site/walk-in all disabled by default).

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
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) — locked decisions DEC-001–010, current safety defaults
- [Waitinglist Lifecycle](waitinglist-lifecycle.md)
- [Assigned Seat & Venue](assigned-seat-and-venue.md)
- [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md)
- [Registration, Queue & Capacity](registration-queue-and-capacity.md)
