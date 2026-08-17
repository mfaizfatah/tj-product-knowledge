---
title: Waitinglist Lifecycle
type: concept
tags: [waitinglist, registration, terang-jakarta]
updated: 2026-08-17
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Waitinglist Lifecycle

Full mechanics of the waitinglist, added to the wiki as part of the 2026-08-17 update to the [Master Business Architecture document](../sources/2026-07-31-master-business-architecture.md). This refines — not replaces — the waitinglist behavior already implied by F-007 in [Feature Baseline](feature-baseline.md); it's the same feature, specified precisely.

## Waitinglist is a separate lifecycle from ticket/payment

Waitinglist can be scoped to a Session, a Ticket Offer, an Attendance Mode, a Venue Zone, or a Seat Category — not just "the Session as a whole."

Canonical states: `WAITLISTED`, `OFFERED`, `OFFER_CLAIMED`, `PROMOTED`, `DECLINED`, `OFFER_EXPIRED`, `REMOVED`.

`REVIEW_REQUIRED` is explicitly **not** a waitinglist lifecycle state — if eligibility/payment/identity needs human review, the waitinglist state stays as-is and the review happens through an Exception Case ([Event Lifecycle](event-lifecycle.md#attendance-scanner-and-exception-desk)) with its own lifecycle.

## Normal flow

```
SESSION_FULL / target capacity unavailable
→ participant joins waitinglist → WAITLISTED
→ capacity releases
→ server selects next eligible participant by authoritative priority
→ atomic target-inventory hold/reservation
→ OFFERED + offer_expires_at + server_time
→ participant claims:
    free/no-payment    → PROMOTED
    payment required   → OFFER_CLAIMED / WAITING_PAYMENT → verified payment → PROMOTED
```

Alternative outcomes from `OFFERED`:

```
├── participant declines  → DECLINED     → release target hold
├── deadline expires      → OFFER_EXPIRED → release target hold
└── eligibility changed   → REMOVED; hand off to Exception Case if staff review is needed
```

## Rules

1. **Priority is server-authoritative.** Current default: `WAITLIST_PRIORITY_POLICY = FIFO_ELIGIBLE_JOIN_TIME`. Refresh, multi-tab, or reconnect never moves a participant up the queue. A Product-approved priority class or reserved allocation has to be an explicit, separate, auditable rule — not quiet reordering.
2. One participant can't hold duplicate active waitinglist entries for the same scope.
3. An offer has `offer_expires_at` and `server_time`; any countdown shown to the Frontend is a representation, not the source of truth.
4. Offered inventory is held/reserved atomically for the offer window so it can't oversell.
5. A notification-provider failure doesn't automatically extend the offer — extension only happens through explicit policy/authorized override.
6. Paid promotion uses a payment deadline tied to the offer/target hold.
7. Payment that's valid before the deadline but whose callback arrives late follows reconciliation; a target that's already been legitimately reassigned can't be reclaimed by a late payment.
8. Re-entry after `DECLINED`, `OFFER_EXPIRED`, or `REMOVED` follows explicit policy. Current default: `WAITLIST_REENTRY_POLICY = REENTRY_AT_END`. `REENTRY_DISABLED` or `REENTRY_PRESERVE_PRIORITY` are only used with a specific Product-approved reason and audit trail.
9. A participant can leave the waitinglist themselves before `OFFERED`, if policy allows it.
10. Mode-switch waitinglist doesn't release the source mode/ticket until target promotion actually commits.
11. For `FULL_SERIES`/`MIXED` Class enrollment, required-Session waitinglist follows the [Registration, Queue & Capacity](registration-queue-and-capacity.md#required-session-capacity-policy) rules and is never hidden behind a Class-level "confirmed" label.

## Relationship to registration/admission state

`WAITINGLIST` and `WAITLISTED` are related but not interchangeable — see [Event Lifecycle — Ticket state is multi-dimensional](event-lifecycle.md#ticket-state-is-multi-dimensional):

```
registration_admission = WAITINGLIST
  ↔ waitinglist_lifecycle = WAITLISTED / OFFERED

waitinglist_lifecycle = OFFER_CLAIMED + payment required
  → registration_admission = WAITING_PAYMENT

waitinglist_lifecycle = PROMOTED
  → registration_admission = CONFIRMED
```

## Known implementation notes

`tj-api`'s actual waitlist implementation has two code-confirmed bugs relevant to this lifecycle — see [Known Bugs](known-bugs.md) BUG-6 (orphaned `PENDING` payment on a lost capacity race) and BUG-7 (no per-session dedup on batch waitlist-expiry notification).

## Related

- [Event Lifecycle](event-lifecycle.md)
- [Registration, Queue & Capacity](registration-queue-and-capacity.md)
- [Assigned Seat & Venue](assigned-seat-and-venue.md)
- [Payment Domain & Reconciliation](payment-domain-and-reconciliation.md)
- [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) — current safety defaults
- [Known Bugs](known-bugs.md)
