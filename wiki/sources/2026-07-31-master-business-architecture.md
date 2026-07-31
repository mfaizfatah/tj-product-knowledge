---
title: Master Business Architecture & System Design Document (v1.6)
type: source
tags: [terang-jakarta, master-baseline, product, architecture]
updated: 2026-07-31
sources: [raw/master-business-architecture/00-index-pointer.md, raw/master-business-architecture/00-master-index.md through 16-risk-mitigation-register.md]
---

# Master Business Architecture & System Design Document (v1.6 Split Baseline)

17-file document set for the **Terang Jakarta Digital Platform** — the master baseline governing product scope, roles/access, features, technical architecture, roadmap, governance, and risk. Ingested as one batch on 2026-07-31 from `terangjakarta-apps/Master Business Architecture & System Design Document.md` + `docs/master/00-16`.

## What this source is

Terang Jakarta is building an **event-first community operations platform** ("operating system for the community") — not a full LMS, not a full tahsin (Quran recitation) app, not a heavy CRM. Year 1 (2026) is scoped tightly to event management, registration/ticketing, check-in, and role-based dashboards.

## Split documents and where their content landed in this wiki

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
