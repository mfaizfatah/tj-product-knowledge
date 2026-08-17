---
title: Roadmap & Release Plan (2026-2028)
type: concept
tags: [roadmap, planning, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Roadmap & Release Plan (2026-2028)

3-year roadmap for the [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Philosophy

> Build the event foundation first, then extend the participant experience, then scale the community ecosystem.

## 3-year summary

| Year | Theme | Outcome |
|---|---|---|
| 2026 | Foundation & Event Excellence | Event process is tidy and scalable |
| 2027 | Learning Experience & Collaboration | Participant experience extends beyond the event itself |
| 2028 | Ecosystem & Scale | Platform becomes a full community digital ecosystem |

Detail per year is in [Terang Jakarta Digital Platform § Scope by year](../entities/terang-jakarta-digital-platform.md#scope-by-year).

## Phase plan

| Phase | Timeline | Focus |
|---|---|---|
| Phase 1 | Q3 2026 | Foundation setup — repo, DB schema, auth baseline, event CRUD, status lifecycle |
| Phase 2 | Q3–Q4 2026 | Registration & ticketing |
| Phase 3 | Q4 2026 | Notification & check-in |
| Phase 4 | Q4 2026 | Dashboard & post-event |
| Phase 5 | 2027 | Learning & collaboration |
| Phase 6 | 2028 | Ecosystem & scale |

Release-level detail (R0–R7) is in [Technical Architecture](technical-architecture.md).

## Roadmap dependencies

| Dependency | Affected area | Mitigation |
|---|---|---|
| WA provider reliability | Ticket/reminder/support | Notification log + resend fallback |
| Email provider reliability | Ticket backup, recap | Stable provider + template |
| Domain/DNS/CDN | Public landing access | Cloudflare setup + monitoring |
| Database stability | All modules | PostgreSQL + backup plan |
| Scanner device/network | Event-day check-in | Manual override fallback |
| TQC app readiness | TQC entry point | Link/embedded access until TQC app is ready — see current-state lock in [Terang Jakarta Digital Platform § TQC boundary](../entities/terang-jakarta-digital-platform.md#tqc-boundary) |

## Owner narrative (for decks)

> Year one builds a clean, genuinely-used event platform foundation. Once event process, ticketing, check-in, and recap are stable, year two extends the participant experience through materials, notes, official recap, speaker/MC directory, and community collaboration. Year three pushes toward greater scale via PWA/mobile enhancement, community intelligence, partner network, and a sustainability model that still fits the community's mission.

## Related

- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
- [Technical Architecture](technical-architecture.md) — release-level (R0–R7) plan
- [Risk Register](risk-register.md) — R-019 (monetization timing risk)
