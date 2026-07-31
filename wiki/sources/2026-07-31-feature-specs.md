---
title: terangjakarta-apps/features/ — Feature Spec Set (30 files)
type: source
tags: [tj-api, feature-specs, terang-jakarta]
updated: 2026-07-31
sources: [raw/feature-specs/*.md]
---

# terangjakarta-apps/features/ — Feature Spec Set (30 files)

30 feature specs from `terangjakarta-apps/features/`, copied into `raw/feature-specs/`. These are dev-ready specs — much more granular than the [Master Business Architecture](2026-07-31-master-business-architecture.md), and mostly describe the **actual** `tj-api`/`terangjakarta-web-frontend` implementation rather than aspirational Year 1 scope. Many files cross-reference each other and read like a living spec that tracks real PRs, bugs, and shipped behavior (some files even contain a "Bugs" section with GitHub issue links and status).

This ingest **supersedes and corrects** parts of [Backend Implementation Status](../concepts/backend-implementation-status.md), which was based on a codebase skim rather than these specs. Key corrections:
- Sessions actually support **three** types: `OFFLINE`, `ONLINE`, `HYBRID` (not just two) — see [tj-api Ticketing & Session Lifecycle](../concepts/tj-api-ticketing-lifecycle.md).
- Payment for `TICKET` type is **auto-confirmed** on proof upload — there is no admin review step for ticket payments (only for `DONATION`/`INFAQ`). This is a deliberate MVP simplification, not a gap.
- A notification log table does **not** exist by design (fire-and-forget goroutines, no persistence) — confirmed gap, not a guess.

## Where each file's content landed

| Source file | Wiki page |
|---|---|
| `session.md`, `class.md`, `ticketing.md`, `hybrid_session.md`, `seat-lock.md`, `waiting-list.md`, `attendance-confirmation.md`, `session-location-label.md` | [tj-api Ticketing & Session Lifecycle](../concepts/tj-api-ticketing-lifecycle.md) |
| `attendance.md`, `online-attendance-join.md` | [tj-api Attendance](../concepts/tj-api-attendance.md) |
| `payment.md`, `payment-proof-cleanup.md`, `admin-payment-filter.md`, `admin-payment-status-session-detail.md`, `admin-view-payment-proof.md` | [tj-api Payment](../concepts/tj-api-payment.md) |
| `auth.md`, `google-sso.md`, `profile.md`, `invite-user.md` | [tj-api Auth & Profile](../concepts/tj-api-auth-profile.md) |
| `email-notification.md`, `whatsapp-notification.md`, `notification-registration-update.md`, `telegram-alerting.md`, `session-report-notification.md` | [tj-api Notifications](../concepts/tj-api-notifications.md) |
| `audit_trail.md`, `admin-participant-phone.md`, `admin-participant-search-sort.md`, `admin-whatsapp-contact-button.md` | [tj-api Admin Operations](../concepts/tj-api-admin-ops.md) |
| `talent-mapping.md`, `masterdata.md` | [Talent Mapping (Elevathon)](../concepts/talent-mapping-elevathon.md) |
| All files' "Bugs" sections | [Known Bugs (tj-api / Frontend)](../concepts/known-bugs.md) |

## Notable discovery: Talent Mapping (Elevathon) is out-of-baseline scope

`talent-mapping.md` describes a fully-specced feature — skill/talent profiling for the **Elevathon** event, admin talent dashboard, and dakwah team formation — that does **not appear anywhere** in the Master Business Architecture. This is either a scope addition made after the baseline was written, or a separate initiative that was never reconciled with the master document. Flagged in [Talent Mapping (Elevathon)](../concepts/talent-mapping-elevathon.md) — worth checking with the team whether this should be folded into the master baseline's traceability matrix.

## Related

- [Master Business Architecture & System Design Document](2026-07-31-master-business-architecture.md)
- [tj-api Backend Codebase Audit](2026-07-31-tj-api-backend-audit.md)
- [Backend Implementation Status](../concepts/backend-implementation-status.md)
