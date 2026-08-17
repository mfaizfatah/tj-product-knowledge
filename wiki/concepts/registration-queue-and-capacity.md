---
title: Registration, Queue & Capacity
type: concept
tags: [registration, queue, capacity, class, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Registration, Queue & Capacity

Class enrollment/capacity policy and the high-traffic registration ("war tiket") flow, added to the wiki as part of the 2026-08-17 update to the [Master Business Architecture document](../sources/2026-07-31-master-business-architecture.md). This is detail behind features already in the baseline (F-004 Registration Form, F-006 Quota Management, F-007 Waitinglist in [Feature Baseline](feature-baseline.md)), not a new product area.

## Class enrollment policies

See [Terang Jakarta Digital Platform — Platform hierarchy](../entities/terang-jakarta-digital-platform.md#platform-hierarchy) for `PER_SESSION` / `FULL_SERIES` / `MIXED`.

## Required-session capacity policy

`FULL_SERIES`/`MIXED` Classes must declare how required-Session capacity is guaranteed:

```
REQUIRED_SESSION_CAPACITY_POLICY
├── GUARANTEE_REQUIRED_SESSIONS      (baseline default)
└── ALLOW_REQUIRED_SESSION_WAITLIST  (only if Product explicitly enables it)
```

**`GUARANTEE_REQUIRED_SESSIONS`** — Class enrollment can only become `CONFIRMED` once every capacity-bearing required Session can be consistently allocated:

```
Class enrollment → determine required Sessions → validate all required capacity
  → atomic/all-or-nothing required allocation → materialize entitlement
  → payment requirement if any → Class enrollment confirmed
```

On `FULL_SERIES`, every packaged Session counts as required unless Product explicitly marks one non-capacity-bearing. On `MIXED`, required Sessions plus whatever electives the participant picked are all in the allocation set. If one required Session can't be allocated, the enrollment must never look confirmed as if the whole package is secured — Backend can use transactions, reservation orchestration, sagas, or an equivalent mechanism, but oversell or phantom entitlement isn't allowed.

**`ALLOW_REQUIRED_SESSION_WAITLIST`** — enrollment can form even with a required Session still short on capacity, but only if that's disclosed *before* the participant confirms. Per-Session entitlement must distinguish `CONFIRMED` / `WAITLISTED` / `CANCELLED` / `NOT_APPLICABLE`, the participant must be able to see which Session is which, the whole series is never called "confirmed" while a required Session is still waitlisted, and promotion follows the normal [Waitinglist Lifecycle](waitinglist-lifecycle.md).

### Package payment

Payment can sit at `CLASS_PACKAGE`, `SESSION_LEVEL`, or `MIXED_PACKAGE_AND_SESSION_ADJUSTMENT` — policy must be explicit per Class. If one payment covers several Sessions: Backend keeps an allocation/breakdown sufficient for refund/credit/adjustment, a participant is never billed twice when Session tickets materialize, partial cancellation/reschedule of one Session follows the package refund/credit policy, and a payment confirmation never makes capacity that actually failed to allocate look available.

### Package reservation, expiry, and payment race

Under `GUARANTEE_REQUIRED_SESSIONS`, all required capacity pending payment is treated as **one logical package reservation**:

```
required allocation set → reserve all required capacity consistently
  → package_hold_expires_at + server_time
  → payment requirement
      verified before deadline → commit all required entitlements
      cancelled/expired         → release/compensate all required reservations exactly once
      outcome ambiguous         → RECONCILIATION_REQUIRED
```

Rules: a package is never `CONFIRMED` if only part of the required set committed; all required reservations share one consistent logical deadline (exact storage mechanism is Backend's call); expiry/cancel releases every required reservation exactly once, or an idempotent-compensation equivalent; a payment callback racing against expiry is resolved by trusted provider transaction time/evidence + authoritative server state — the Frontend's local countdown never decides the outcome; late payment after a required reservation has already been legitimately released can't seize another participant's capacity — use re-allocation (if still available), waitinglist, or refund/credit/reconciliation instead; partial technical failure during reserve/commit/release can't produce a "half-confirmed series" — use recovery/compensation and `RECONCILIATION_REQUIRED`; the set of Sessions in a package/required-set must be auditable/versioned, and adding/removing a required Session after enrollment is active is an impact-aware Class/Run offering change, not a silent retroactive edit to entitlement, price, or capacity.

## High-traffic registration flow (war tiket, ~3,000 participants)

Normal flow:

```
Login → profile minimum → pick effective Class/Run offering or Session enrollment
  → pick Session/mode/ticket offer → validate requirement
  → atomic inventory allocation/hold → (if ASSIGNED_SEAT active: atomic seat hold)
  → payment if needed → ticket/status
```

Before registration opens, the Session page stays public and cacheable. Recommended UX around the open moment:

```
H-24 / H-1: user can log in early, check minimum profile, see countdown
At open: authenticated user requests a queue token → waiting room shows position/status
  → system admits users in stages → user submits registration idempotently
  → inventory allocated atomically → (if ASSIGNED_SEAT active: seat held/allocated atomically)
```

Waiting-room UI runs in a focused mode: back is warning-gated, help stays available, bottom nav is hidden so state isn't lost, the queue token is stored securely, heartbeat + server time drive the countdown, manual refresh gives no advantage, and one account can't get multiple queue positions from multiple tabs/devices.

Waiting-room states (UI orchestration states, not a required single Backend enum): `NOT_OPEN`, `AUTH_REQUIRED`, `PROFILE_REQUIRED`, `QUEUE_JOINING`, `QUEUED`, `ADMITTED`, `REGISTERING`, `CONFIRMED`, `WAITING_PAYMENT`, `WAITINGLIST`, `SESSION_FULL`, `PAUSED`, `RECOVERING`, `EXPIRED`, `OUTCOME_UNKNOWN`.

Fairness/reliability rules: one identity follows the canonical duplicate/active-registration rule; important mutations use an idempotency key; inventory allocation (and seat hold, if `ASSIGNED_SEAT` is active) is an atomic decision; duplicate retry returns the same canonical prior result; the Frontend's own counter is never the source of truth; a queue pause doesn't erase position; re-authentication has a grace period bound to the account and queue token; load tests must prove zero oversell at the agreed concurrency target; registration/ticket state and the required durable notification intent are recorded atomically (or with equivalent reliability guarantees); a downstream notification-provider failure after that intent is stored never cancels the registration; failing to record the durable intent itself is a transaction/recovery-policy issue, not just "the WhatsApp send failed."

## Related

- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) — platform hierarchy, current safety defaults
- [Waitinglist Lifecycle](waitinglist-lifecycle.md)
- [Assigned Seat & Venue](assigned-seat-and-venue.md)
- [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md)
- [Technical Architecture](technical-architecture.md) — high-traffic architecture outcome
- [Event Lifecycle](event-lifecycle.md)
- [Feature Baseline](feature-baseline.md) — F-004, F-006, F-007
