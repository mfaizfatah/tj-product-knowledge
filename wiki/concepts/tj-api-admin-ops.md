---
title: tj-api Admin Operations & Audit Trail
type: concept
tags: [tj-api, admin, audit, master-data, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# tj-api Admin Operations & Audit Trail

Admin-facing tooling and the audit log implementation in `tj-api`, from `audit_trail.md`, `admin-participant-phone.md`, `admin-participant-search-sort.md`, `admin-whatsapp-contact-button.md`, and `masterdata.md` (see [source](../sources/2026-07-31-feature-specs.md)).

## Audit trail (actual implementation)

Confirms and refines [Backend Implementation Status § Audit log](backend-implementation-status.md): `audit_logs` uses `actor_id`, `action`, `resource_type`, `resource_id`, `status` (`success`/`failed`), `error_message`, `created_at` — it does **not** store `before_value`/`after_value`/`reason` as the master baseline's F-025 spec calls for. Written asynchronously (goroutine, fire-and-forget) by a global `AuditLogger` middleware that checks each request's route against an explicit `auditRouteMap` — only routes in that map get logged, not everything.

Currently audited: profile update, ticket book/cancel, image delete (user actions); class/session create/update/delete, admin ticket cancel, attendance scan/manual record (admin actions). **Not audited:** login/register (no JWT context yet to identify an actor at that point) — a deliberate, documented exception, not an oversight.

Query endpoint: `GET /admin/audit-logs`, filterable by `actor_id`, `action`, `resource_type`, `status`, date range, paginated.

## Admin participant list — search, sort, contact shortcuts

The session detail page's participant table (`/admin/[seriesId]/sessions/[sessionId]`) accumulated three incremental features:
1. **Phone number display** — `user_phone`/`phone_number` shown under email in all three tabs (Offline Registered/Attended, Online Registered); backend already returned this, purely a frontend gap that got closed.
2. **Search + sort** — backend-side (not client-side) search by participant name (`ILIKE`, case-insensitive substring) and sort by name or registration time. Chosen as backend-side because the endpoint already returns the full unpaginated ticket list for a session, and this establishes a reusable pattern (dynamic `ORDER BY` via `CASE WHEN`, since sqlc can't parameterize `ORDER BY` directly) intended to be reused for payments/waitlist listings later.
3. **WhatsApp contact shortcut** — a button next to each participant with a phone number that opens `wa.me/<digits>?text=<greeting>` in a new tab, purely to speed up the Payment Support team's manual reminder flow (see [RBAC & Privacy Rules § Payment follow-up](rbac-privacy.md#payment-follow-up--manual-reminder-flow) — this is the actual UI-level tool implementing that master-baseline concept). No backend change, no click tracking.

These three are a good example of the master baseline's Finance/Support "operational queue" requirement ([Actors & Roles § Operational queue baseline](../entities/actors-roles.md#operational-queue-baseline-per-actor)) actually shipping in `tj-api`, piece by piece, ahead of any explicit F-0xx ticket for it.

## Master Data

Read-only reference data in a **separate PostgreSQL database** (`master_data`), sourced from BPS (Indonesia's statistics agency): `provinsi` (38), `kabupaten` (515 regencies/cities), `kecamatan` (7,290 districts), `kelurahan` (84,309 villages), plus an `occupations` table. Imported manually by ops, not via `golang-migrate`. All endpoints public, gated by `X-Api-Key` only. If `master_data_db.host` is unset in config, the entire feature (routes included) is skipped — graceful degradation, not a hard failure.

This is what powers the cascading province→regency→district→village address form in [tj-api Auth & Profile § Profile](tj-api-auth-profile.md#profile) and is the reference data source for `talent-mapping.md`'s "Kota domisili" field.

## Related

- [Backend Implementation Status](backend-implementation-status.md)
- [Actors & Roles](../entities/actors-roles.md) — operational queue concept this partially fulfills
- [RBAC & Privacy Rules](rbac-privacy.md) — payment follow-up flow this tooling serves
- [Talent Mapping (Elevathon)](talent-mapping-elevathon.md)
