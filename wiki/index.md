# Index

Catalog of all wiki pages. Updated on every ingest.

## Entities
- [Terang Jakarta Digital Platform](entities/terang-jakarta-digital-platform.md) — event-first community operations platform; product scope, Unit/Class/Run/Session hierarchy, TQC boundary, business rules, safety defaults (updated: 2026-08-17)
- [Actors & Roles](entities/actors-roles.md) — catalog of all platform actors, logical surfaces, workspace principle, dashboards, operational queues (updated: 2026-08-17)

## Concepts
- [RBAC & Privacy Rules](concepts/rbac-privacy.md) — detailed permission logic, payment follow-up flow, privacy matrix, cross-repo governance chain (updated: 2026-08-17)
- [Feature Baseline (F-001 to F-026)](concepts/feature-baseline.md) — MVP feature list, priorities, acceptance criteria, open questions & defaults (updated: 2026-08-17)
- [Event Lifecycle & SOP](concepts/event-lifecycle.md) — status lifecycle, ticket-state dimensions, session-change lifecycle, scanner/exception desk, stage-by-stage SOP (updated: 2026-08-17)
- [Notes Experience (Hybrid Notes)](concepts/notes-experience.md) — participant notes product decision, MVP scope (updated: 2026-07-31)
- [Official Recap & Community Highlights](concepts/official-recap-community-highlights.md) — post-event content model (updated: 2026-07-31)
- [Speaker & MC Directory, Rundown, Community Collaboration](concepts/speaker-mc-directory.md) — speaker/MC portfolio, rundown, partner staging (updated: 2026-07-31)
- [Technical Architecture, Data Model & Scaling Triggers](concepts/technical-architecture.md) — Year 1 stack, delivery releases, scaling trigger matrix, Global UI State Model, high-traffic outcome (updated: 2026-08-17)
- [Roadmap & Release Plan (2026-2028)](concepts/roadmap-release-plan.md) — 3-year roadmap and phase plan (updated: 2026-07-31)
- [Governance, Quality Gates & Traceability](concepts/quality-gate.md) — publish/registration/event-day/release gates, contract governance chain, traceability rules (updated: 2026-08-17)
- [Risk & Mitigation Register](concepts/risk-register.md) — 20 tracked risks with owners and escalation triggers (updated: 2026-07-31)
- [Waitinglist Lifecycle](concepts/waitinglist-lifecycle.md) — WAITLISTED→OFFERED→PROMOTED state machine, priority/re-entry policy (updated: 2026-08-17)
- [Registration, Queue & Capacity](concepts/registration-queue-and-capacity.md) — Class enrollment policies, required-session capacity guarantee, high-traffic queue flow (updated: 2026-08-17)
- [Assigned Seat & Venue](concepts/assigned-seat-and-venue.md) — seat map/hold/assignment state machine, venue visibility, ticket offer/zone capacity (updated: 2026-08-17)
- [Payment Domain & Reconciliation](concepts/payment-domain-and-reconciliation.md) — Product-level payment/refund/settlement target spec, with gap analysis vs. actual tj-api implementation (updated: 2026-08-17)
- [Backend Implementation Status (tj-api)](concepts/backend-implementation-status.md) — actual schema/feature coverage vs. master baseline, confirmed decisions (updated: 2026-07-31)
- [tj-api Ticketing & Session Lifecycle](concepts/tj-api-ticketing-lifecycle.md) — Class/Session/Ticket mechanics, HYBRID mode, seat lock, waitlist, attendance confirmation (updated: 2026-07-31)
- [tj-api Attendance](concepts/tj-api-attendance.md) — QR scan, manual, and self-service link-click attendance methods (updated: 2026-07-31)
- [tj-api Payment](concepts/tj-api-payment.md) — TICKET auto-confirm vs. DONATION/INFAQ admin review, proof cleanup, admin payment views (updated: 2026-07-31)
- [tj-api Auth & Profile](concepts/tj-api-auth-profile.md) — JWT auth, Google SSO, profile completeness, batch user invite (updated: 2026-07-31)
- [tj-api Notifications](concepts/tj-api-notifications.md) — WhatsApp/Email participant notifications, Telegram ops alerting, session report digest (updated: 2026-07-31)
- [tj-api Admin Operations & Audit Trail](concepts/tj-api-admin-ops.md) — audit log implementation, participant search/sort/contact tools, master data (updated: 2026-07-31)
- [tj-api Error Code Glossary](concepts/tj-api-error-codes.md) — every machine-readable error code across auth/class/session/ticketing/waitlist/payment/attendance, with status-code pattern (updated: 2026-08-17)
- [Talent Mapping (Elevathon)](concepts/talent-mapping-elevathon.md) — skill/talent profiling feature; confirmed separate initiative, not part of master baseline (updated: 2026-07-31)
- [Known Bugs (tj-api / Frontend)](concepts/known-bugs.md) — open and fixed bugs pulled from feature specs (updated: 2026-07-31)
- [Operational SOPs & Incident Runbook](concepts/operational-sops.md) — per-role workflow SOPs, escalation paths, incident response runbook (updated: 2026-07-31)

## Sources
- [Master Business Architecture & System Design Document](sources/2026-07-31-master-business-architecture.md) — master baseline for Terang Jakarta Digital Platform; originally a 17-file split (2026-07-31), updated in place 2026-08-17 with a consolidated full-parity revision
- [tj-api Backend Codebase Audit](sources/2026-07-31-tj-api-backend-audit.md) — live codebase inspection of terangjakarta-web-backend (ingested: 2026-07-31)
- [terangjakarta-apps/features/ — Feature Spec Set (30 files)](sources/2026-07-31-feature-specs.md) — dev-ready feature specs, corrects and extends the backend audit (ingested: 2026-07-31)
- [terangjakarta-apps/docs/operational/ — SOP Set (9 files)](sources/2026-07-31-operational-sop.md) — per-role operational SOPs and incident runbook (ingested: 2026-07-31)

## Comparisons
- [Document vs. Implementation — Structural Gaps](comparisons/document-vs-implementation-structural-gaps.md) — role model, ticket/payment state depth, seat/venue, Class enrollment policy, mode switch vs. what tj-api actually has (updated: 2026-08-17)
