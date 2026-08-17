---
title: tj-api Backend Codebase Audit
type: source
tags: [tj-api, backend, implementation, terang-jakarta]
updated: 2026-07-31
sources: [/Users/faiz-jdp/Documents/Projects/terangjakarta/terangjakarta-web-backend]
---

# tj-api Backend Codebase Audit

Direct inspection of `terangjakarta-web-backend` (internal name `tj-api`) on 2026-07-31, to check actual implementation state against the [Master Business Architecture](2026-07-31-master-business-architecture.md) baseline and resolve open product questions. This is a live codebase, not a static document — treat this summary as a snapshot; re-check the repo directly for current state on any future question.

## What exists

- **Architecture:** Clean Architecture in Go (Gin), 4 layers (delivery/http → usecase → repository → domain), sqlc for type-safe SQL, PostgreSQL 15. Documented in `docs/system-design.md` and `docs/adr/`.
- **Auth:** stateless JWT (15-min access / 7-day refresh), email+password and Google SSO, `X-Api-Key` for service-to-service. Roles: `USER`, `ADMIN` only (no finer-grained roles yet — see gap below).
- **Core domain tables:** `users`, `user_profiles`, `classes`, `sessions`, `tickets`, `payments`, `waiting_list`, `attendances`, `audit_logs`, `images`.
- **Hierarchy implemented:** `classes` (≈ Kegiatan/Series) → `sessions` (≈ Event/Sesi), **one level only**. `classes 1:N sessions` — multi-session events are already built.
- **Payment:** `sessions.price_min`; if 0, ticket auto-confirms with no payment step; if >0, ticket goes `WAITING_PAYMENT` pending QRIS proof upload, auto-confirmed on proof submission (no admin review for ticket-type payments).
- **Notification:** WhatsApp via Fonnte gateway + email via Resend, both fire-and-forget goroutines, no retry in v1.
- **Ops:** cron jobs for session status transitions, ticket/waitlist expiry, attendance blast/expiry reminders.

## Key gap vs. master baseline

**No `programs`/`units` table exists.** The master baseline's 3-level hierarchy (Unit/Program → Kegiatan/Series → Event/Sesi — see [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md#platform-hierarchy)) is currently flattened to 2 levels in the actual schema (`classes → sessions`). Adding a top-level Unit/Program concept (e.g. to formally group Terang Jakarta / TerangKids / Terang Learning / TQC) would require a genuinely new table and a migration linking `classes` to it — not a small addition.

This gap became directly relevant when a proposal was raised to make TQC a full platform Unit (see [Feature Baseline § Open questions](../concepts/feature-baseline.md#open-questions--recommended-defaults-not-yet-locked) and [TQC boundary](../entities/terang-jakarta-digital-platform.md#tqc-boundary)) — the proposal was reviewed and rejected, keeping DEC-002/DEC-003 as originally locked. Worth remembering if a Unit/Program table does get built later for other reasons (e.g. TerangKids): building it does not by itself imply TQC should use it.

## Other gaps / notable deltas vs. baseline

- **Roles:** only `USER`/`ADMIN` exist in code. The master baseline's much finer actor catalog (Panitia, Volunteer Scanner, MC, Speaker, Finance, Content, Support, Partner, DevOps, Auditor — see [Actors & Roles](../entities/actors-roles.md)) is not yet reflected in the role model. This is a substantial build-out, not yet started.
- **Payment verification:** ticket payments auto-confirm on proof upload with no admin review step — the master baseline's Finance follow-up queue/manual verification flow ([RBAC & Privacy Rules § Payment follow-up](../concepts/rbac-privacy.md#payment-follow-up--manual-reminder-flow)) isn't built yet.
- **`user_profiles` is richer than "basic":** already includes gender, date of birth, occupation, and full address hierarchy (province/regency/district/village) — worth checking whether this was intentional or scope crept past the "basic only" product decision.
- **Notes, Official Recap, Community Highlights, Speaker/MC Directory, Rundown:** none of these appear in the current schema — consistent with them being Year 2 (2027) roadmap items, not Year 1.
- **Audit log:** exists (`audit_logs` table) but schema is leaner than the baseline's spec (`actor_role`, `before_value`, `after_value`, `reason` fields aren't all present — current table has `actor_id`, `action`, `resource_type`, `resource_id`, `status`, `error_message`).

## Related

- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
- [Feature Baseline](../concepts/feature-baseline.md) — resolved open questions
- [Technical Architecture](../concepts/technical-architecture.md) — planned vs. actual stack comparison would be useful future work
- [Backend Implementation Status](../concepts/backend-implementation-status.md)
