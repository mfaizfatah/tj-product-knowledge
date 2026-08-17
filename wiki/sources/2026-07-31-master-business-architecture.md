---
title: Master Business Architecture & System Design Document
type: source
tags: [terang-jakarta, master-baseline, product, architecture]
updated: 2026-08-17
sources: [raw/master-business-architecture/00-index-pointer.md, raw/master-business-architecture/00-master-index.md through 16-risk-mitigation-register.md, raw/master-business-architecture-fullparity/master-business-architecture-and-system-design-document.md]
---

# Master Business Architecture & System Design Document

Governing baseline for the **Terang Jakarta Digital Platform** — product scope, domain model, roles/access, features, technical architecture, roadmap, governance, and risk. This is the single most-cited source in the wiki; most entity/concept pages trace back to it in some form.

**Version history (same underlying document, not two different sources):**

1. **2026-07-31 — v1.6 Split Baseline.** 17-file set (`docs/master/00-16`) ingested from `terangjakarta-apps/`. See "Original split ingest" below for the file→page map.
2. **2026-08-17 — Full-Parity consolidated update.** The root file `terangjakarta-apps/Master Business Architecture & System Design Document.md` had evolved into a single, much more detailed 38-section document (archived at `raw/master-business-architecture-fullparity/master-business-architecture-and-system-design-document.md`), derived from a `TERANG-JAKARTA-ALL-IN.md` compilation and routed through a formal `DEVELOPMENT-SOURCE-OF-TRUTH.md` change-control chain (contract IDs like `CTR-PAY-001`, a contract registry/acceptance registry, governed sign-off gates). This is treated as an **update to the same baseline**, not a new requirements document — it mostly adds precision (explicit state machines, orthogonal ticket/payment/waitinglist dimensions, seat/venue mechanics, global UI state model) to product rules that were already locked, rather than introducing new product decisions. Existing wiki pages were refreshed in place rather than duplicated. Where the new document genuinely introduces a new default/rule not implied by the original split baseline, it's noted as such on the relevant page.

## What this source is

## What this source is

Terang Jakarta is building an **event-first community operations platform** ("operating system for the community") — not a full LMS, not a full tahsin (Quran recitation) app, not a heavy CRM. Year 1 (2026) is scoped tightly to event management, registration/ticketing, check-in, and role-based dashboards.

## 2026-08-17 update — what changed and where it landed

The full-parity document keeps the same product (event/community operating platform), the same domain hierarchy (now spelled out as **Unit → Class → optional Class Run/Batch/Edition → Session**, where "Class" is the same durable program identity previously called Kegiatan/Series, and "Session" is the canonical entity behind the UI term "Event"), and the same locked decisions (DEC-001–010 below still hold). What's new is depth: every state machine that used to be one enum is now spelled out as several orthogonal dimensions, several previously-implicit rules got explicit canonical names and defaults, and a formal contract/change-governance layer was added.

Refreshed pages (updated in place, not duplicated):

| Page | What changed |
|---|---|
| [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) | Hierarchy relabeled Unit/Class/Run/Session; added architecture reading-model funnel, non-negotiable invariants, current safety defaults (Section 33), TQC current-state lock detail |
| [Actors & Roles](../entities/actors-roles.md) | Actor catalog expanded to match the fuller workspace/scope table (Owner vs Unit Admin vs Class Admin vs Session Admin now distinguished); added the 4 logical surfaces (Guest, Participant, Ops/Admin, Public Content/Campaign) |
| [Event Lifecycle & SOP](../concepts/event-lifecycle.md) | Added the 9 orthogonal ticket-state dimensions (ticket/registration/waitinglist/payment/refund/attendance-confirmation/mode-change/schedule-ack/attendance), session-change impact-aware lifecycle, scanner/exception-desk states, attendance-confirmation default (H-6) |
| [RBAC & Privacy Rules](../concepts/rbac-privacy.md) | Added privacy principles, sensitive-data boundary table, and the cross-repo ownership/development-gate chain (Docs/Product vs Backend vs Frontend authority, CTR contract routing) |
| [Technical Architecture](../concepts/technical-architecture.md) | Added the Global UI State Model (view/access/input/connectivity/processing/lifecycle/failure states), high-traffic (3,000-participant) architecture outcome, analytics allowlist |
| [Governance, Quality Gates & Traceability](../concepts/quality-gate.md) | Added the formal contract-governance chain, acceptance-summary checklist, and current safety-default enum (waitlist policy, group booking, transfer, resale, etc.) |

New pages (concepts that existed only implicitly or fragmentarily before, now substantial enough for their own page):

| Page | Covers |
|---|---|
| [Waitinglist Lifecycle](../concepts/waitinglist-lifecycle.md) | Full WAITLISTED→OFFERED→PROMOTED lifecycle, priority/re-entry policy |
| [Registration, Queue & Capacity](../concepts/registration-queue-and-capacity.md) | Class enrollment policies (PER_SESSION/FULL_SERIES/MIXED), required-session capacity policy, high-traffic queue/war-tiket flow |
| [Assigned Seat & Venue](../concepts/assigned-seat-and-venue.md) | Seat map/hold/assignment state machine, venue visibility, ticket offer/zone capacity |
| [Payment Domain & Reconciliation](../concepts/payment-domain-and-reconciliation.md) | Payment method/verification/reconciliation/settlement/refund state machines — the Product-level target spec, cross-linked against the actual `tj-api` implementation in `concepts/tj-api-payment.md` |

**Not ingested (flagged, not a gap):** the new document references two upstream governance documents in the same repo — `TERANG-JAKARTA-ALL-IN.md` (its compilation source) and `Development-Source-of-Truth.md` (the coding-authority routing document) — plus a large set of not-yet-written sub-documents it points to (`docs/master/17-26`, `docs/contracts/12-16`, `docs/contracts/actor-menu-state-exception-registry.json`, `docs/diagrams/`, `docs/backend-coordination/`). None of these were part of this ingest; worth sourcing later if the team wants the full contract-registry/registry-JSON detail rather than the Master document's summary of it.

## Split documents and where their content landed in this wiki (original 2026-07-31 ingest)

| # | Document | Wiki page(s) it fed |
|---|---|---|
| 00 | Master Baseline Index | [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) |
| 01 | Product & Business Architecture | [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) |
| 02 | Actor, Role & Access Baseline | [Actors & Roles](../entities/actors-roles.md), [RBAC & Privacy Rules](../concepts/rbac-privacy.md) |
| 03 | Feature Baseline & Acceptance | [Feature Baseline](../concepts/feature-baseline.md) |
| 04 | Notes Experience Baseline | [Notes Experience](../concepts/notes-experience.md) |
| 05 | Official Recap & Community Highlights | [Official Recap & Community Highlights](../concepts/official-recap-community-highlights.md) |
| 06 | Speaker, MC Directory & Collaboration | [Speaker & MC Directory](../concepts/speaker-mc-directory.md) |
| 07 | Completeness, Lifecycle, SOP, Reporting | [Event Lifecycle](../concepts/event-lifecycle.md) |
| 08 | Dashboard & App Development Coverage | [Actors & Roles](../entities/actors-roles.md) (dashboard sections) |
| 09 | App Development Delivery Plan | [Technical Architecture](../concepts/technical-architecture.md) |
| 10 | Final Gap Lock — Dev-Ready | [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) (Decisions), [Risk Register](../concepts/risk-register.md) |
| 11 | Technical Architecture & Scaling | [Technical Architecture](../concepts/technical-architecture.md) |
| 12 | Roadmap & Release Plan | [Roadmap & Release Plan](../concepts/roadmap-release-plan.md) |
| 13 | Documentation & PPT Package | (index only — not deep-filed; see note below) |
| 14 | Governance & Quality Gate | [Quality Gate](../concepts/quality-gate.md) |
| 15 | Traceability Matrix | [Quality Gate](../concepts/quality-gate.md) (traceability section) |
| 16 | Risk & Mitigation Register | [Risk Register](../concepts/risk-register.md) |

Doc 13 (Documentation & PPT Package) is a meta-index of deck/diagram files (PPTX, Mermaid diagrams under `docs/diagrams/`, `docs/ppt/`, `docs/pptx/`) that don't exist as content in this wiki. **Decision (2026-07-31): not ingesting these** — out of scope for this wiki, not a pending gap.

## Key locked decisions (DEC-001 to DEC-010)

1. Year 1 focuses exclusively on the event platform.
2. TQC/Tahsin (Quran recitation program) is **not** fully integrated into the main platform.
3. TQC gets only an entry point / embedded access on the main platform; the full tahsin app is separate.
4. TQC "kajian" (study sessions) that are event-shaped can still use the event module.
5. Business process flow must be end-to-end and actor-owned.
6. Schedule publish (`publish_at` + auto-publish) is in MVP scope.
7. Event lifecycle must be safe through to archived.
8. Roadmap horizon is 3 years: 2026 / 2027 / 2028.
9. Role-based dashboards are mandatory for admin, panitia, finance, support, content, MC/speaker, participant.
10. Owner-facing decks use value/benefit language, not a hard investment pitch.

## Notable gap / open question

Doc 13 references a diagram package (`docs/diagrams/`) and PPT package (`docs/ppt/`, `docs/pptx/`) that weren't included in this ingest — worth sourcing if visual/deck material becomes relevant to future questions.
