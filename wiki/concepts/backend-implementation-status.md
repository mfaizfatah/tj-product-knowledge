---
title: Backend Implementation Status (tj-api)
type: concept
tags: [tj-api, backend, implementation-status, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-tj-api-backend-audit.md, ../sources/2026-07-31-feature-specs.md]
---

# Backend Implementation Status (tj-api)

Snapshot comparing what the [Master Business Architecture](../entities/terang-jakarta-digital-platform.md) baseline specifies against what actually exists in `terangjakarta-web-backend` (`tj-api`) as of 2026-07-31 (see [source](../sources/2026-07-31-tj-api-backend-audit.md)). Re-verify against the live repo before relying on this for anything time-sensitive — code moves faster than this wiki.

**Update (2026-07-31, same day):** ingesting `terangjakarta-apps/features/` (30 dev-ready specs — see [source](../sources/2026-07-31-feature-specs.md)) corrected several rows below that were based only on a codebase skim. Corrections are marked inline. For full detail on any ticketing/payment/attendance/notification behavior, prefer the dedicated pages linked in each row over this summary table.

## Actual current schema

```
users          (email, password_hash, role: USER|ADMIN, auth_provider: EMAIL|GOOGLE)
user_profiles  (full_name, phone, bio, gender, DOB, occupation, full address hierarchy)
classes        (title, category, status: DRAFT|PUBLISHED|ARCHIVED)      ≈ Kegiatan/Series
sessions       (class_id, type: OFFLINE|ONLINE|HYBRID, capacity, starts/ends_at, price_min)  ≈ Event/Sesi
tickets        (session_id, status: CONFIRMED|WAITING_PAYMENT|CANCELLED, QR)
payments       (session_id, amount, type: TICKET|DONATION|INFAQ, status)
waiting_list   (session_id, status: PENDING|NOTIFIED|CONFIRMED|EXPIRED|CANCELLED)
attendances    (ticket_id, method: QR_SCAN|MANUAL)
audit_logs     (actor_id, action, resource_type, resource_id, status)
images         (r2_key, mime_type, is_public)
```

`classes 1:N sessions` — no separate Unit/Program level exists above `classes`.

## Feature baseline coverage: built vs. not yet

| Feature area (master baseline) | Status in `tj-api` |
|---|---|
| Event setup (F-001) | ✅ Built as `classes` + `sessions` (2-level, not 3-level hierarchy) — full detail in [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md) |
| Schedule publish (F-002) | ⚠️ Not confirmed built — no `publish_at`/scheduled-publish mechanism found in either the codebase skim or the 30 feature specs. `class_status`/`session_status` (DRAFT/PUBLISHED) exist but publishing appears to be a manual admin status change, not a scheduler |
| Registration + duplicate check (F-004/F-005) | ✅ Built — atomic capacity-safe ticket insert prevents overbooking; one active ticket per user per session via partial unique index. See [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md) |
| Quota/waitinglist (F-006/F-007) | ✅ Built, richer than assumed — full FIFO waitlist with 10-min confirm window, HYBRID-aware, requeue-not-update pattern. See [tj-api Ticketing & Session Lifecycle § Waitlist](tj-api-ticketing-lifecycle.md#waitlist) |
| QR ticket (F-008) | ✅ Built — `ticket_code` UUID + `short_code`, QR image generated client-side, raw UUID is the only QR payload |
| WA/email delivery (F-009) | ✅ Built — Watzap (WA, not Fonnte — **correction**, see [tj-api Notifications](tj-api-notifications.md)) + Resend (email), fire-and-forget, no retry yet |
| Reminder H-1/Hari-H (F-010) | ✅ Built, but as two **separate** mechanisms, not one: seat-lock expiry (payment window) and attendance-confirmation H-6/H-2 blast — see [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md) |
| QR scanner check-in (F-011) | ✅ Built — `/admin/attendance/scan`, in-browser scanner (old RN scanner app deprecated). See [tj-api Attendance](tj-api-attendance.md) |
| Manual check-in override (F-012) | ✅ Built — `/admin/tickets/:id/attend`; plus a third method, `LINK_CLICK`, for participant self-service online join |
| Online attendance (F-013) | ✅ Built, and **HYBRID sessions also exist** (**correction** — not just OFFLINE/ONLINE as first noted) — see [tj-api Ticketing & Session Lifecycle § Session types](tj-api-ticketing-lifecycle.md#session-types-three-not-two) |
| Payment/infaq monitoring (F-014) | ✅ Built as designed, not a gap — **correction**: TICKET-type auto-confirm on proof upload is a deliberate MVP choice (no admin review needed), DONATION/INFAQ do go through admin confirm/reject. See [tj-api Payment](tj-api-payment.md) |
| Resend ticket (F-015) | ⚠️ Exists only as a standalone script (`script/resend_ticket/`), not an admin API endpoint |
| Notification log (F-016) | ❌ Confirmed absent by design, not just unseen — fire-and-forget dispatch with no persistence table; only WARN logs + Telegram alerts on failure. See [tj-api Notifications § Confirmed gap](tj-api-notifications.md#confirmed-gap-no-persisted-notification-log) |
| Admin/Panitia/Finance/Support dashboards (F-017–020) | ⚠️ Only `ADMIN` role exists in the JWT role model — no role separation. However, some Finance/Support *functionality* already exists piecemeal (payment filters, WA contact shortcuts, Telegram payment digest) without formal role separation — see [tj-api Admin Operations](tj-api-admin-ops.md) and [tj-api Notifications § Session Report](tj-api-notifications.md#internal-ops-telegram-alerting) |
| Materials/Recap (F-021) | ❌ Not built |
| Feedback form (F-023) | ❌ Not found in schema |
| Event archive (F-024) | ⚠️ `ARCHIVED` class status exists; session-level archive behavior unclear |
| Audit log (F-025) | ✅ Built, but leaner schema than baseline spec (no `before_value`/`after_value`/`reason` fields); explicitly excludes login/register (no actor context yet). See [tj-api Admin Operations § Audit trail](tj-api-admin-ops.md#audit-trail-actual-implementation) |
| TQC entry point (F-026) | ❌ Not built — and per 2026-07-31 discussion, should stay boundary-limited, not become a platform Unit |
| — (not in baseline) | **Talent Mapping (Elevathon)** — fully specced, unclear if built yet, not in master baseline at all. See [Talent Mapping (Elevathon)](talent-mapping-elevathon.md) |

## Confirmed product decisions (resolved 2026-07-31)

See [Feature Baseline § Open questions](feature-baseline.md#open-questions--recommended-defaults-not-yet-locked) for full detail. Payment optional, online attendance required, multi-session events supported, login required, basic profile (though actual implementation is richer than "basic"), WhatsApp mandatory — all confirmed and already matched by `tj-api`. TQC explicitly stays entry-point-only, not merged as a platform Unit — this was proposed and rejected, keeping [DEC-002/DEC-003](quality-gate.md) and [risk R-001](risk-register.md) unchanged.

## Structural gap to flag for planning

Adding a Unit/Program table (needed for the full 3-level hierarchy, and potentially for other units like TerangKids/Terang Learning even without TQC) is still an open structural task — not started, not blocked by the TQC decision, but the TQC decision means **it should not be built as a TQC-enablement feature** if/when it happens.

## Related

- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md)
- [Feature Baseline](feature-baseline.md)
- [Technical Architecture](technical-architecture.md) — planned Year 1 stack (compare against actual: Go/Gin/PostgreSQL/R2/Watzap/Resend all match)
- [Risk Register](risk-register.md) — R-001 (TQC scope creep)
- [tj-api Ticketing & Session Lifecycle](tj-api-ticketing-lifecycle.md), [tj-api Attendance](tj-api-attendance.md), [tj-api Payment](tj-api-payment.md), [tj-api Auth & Profile](tj-api-auth-profile.md), [tj-api Notifications](tj-api-notifications.md), [tj-api Admin Operations](tj-api-admin-ops.md) — detailed pages behind this summary
- [Known Bugs](known-bugs.md)
- [Talent Mapping (Elevathon)](talent-mapping-elevathon.md)
- [Document vs. Implementation — Structural Gaps](../comparisons/document-vs-implementation-structural-gaps.md) — the 2026-08-17 update's deeper structural comparison against the full-parity baseline (role model, ticket/payment state depth, seat/venue, Class enrollment policy)
