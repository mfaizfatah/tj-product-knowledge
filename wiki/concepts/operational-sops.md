---
title: Operational SOPs & Incident Runbook
type: concept
tags: [sop, runbook, operational, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-operational-sop.md]
---

# Operational SOPs & Incident Runbook

Day-to-day workflow guidance per role, and the incident response runbook, for [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) (see [source](../sources/2026-07-31-operational-sop.md)). Access boundaries here match [Actors & Roles](../entities/actors-roles.md) and [RBAC & Privacy Rules](rbac-privacy.md) — not repeated in full; this page focuses on the workflow/escalation content that's new.

## Cross-cutting principles

SOPs must be practical; never expose participant data to a role that doesn't need it; every sensitive action needs a reason/audit log; when in doubt, escalate to Admin Event or Owner.

## Owner & Admin Event Playbook

Event lifecycle checklist across five stages: **Before** (title/date/location, landing content, quota/waitinglist rule, payment rule, speaker/MC, rundown, ticket/QR, notification templates, panitia/scanner assignment, finance dashboard readiness) → **Publish** (only if landing approved, quota defined, registration form ready, ticket template ready, notification tested, PIC assigned) → **During Registration** (monitor confirmed/waitinglist/duplicates/delivery failures/payment status/support cases) → **Event Day** (scanner active, check-in summary, manual check-in queue, onsite payment issues, rundown changes, Q&A moderation) → **After** (attendance report, finance reconciliation closed, Official Recap drafted, material consent checked, Community Highlights curated, feedback reviewed, event archived).

Cancel/reschedule requires: a reason, participant notification, updated public landing, refund coordination if paid, audit log. Explicit "don't": never give full admin access broadly, never export raw data without need, never read private notes, never change payment settings without owner/finance alignment.

## Panitia / PIC Event SOP

Scoped strictly to assigned event. Check-in flow: participant shows QR → panitia/volunteer scans → system shows valid/invalid/duplicate/wrong-event → success or search/escalate. Manual check-in allowed when QR won't open, device problems, or admin confirms registration — always requires reason + actor + timestamp + audit log.

**Escalation table** (the most operationally useful new content in this SOP set):

| Issue | Escalate to |
|---|---|
| Payment unclear | Finance |
| Ticket not found | Support/Admin Event |
| Wrong event ticket | Admin Event |
| Public schedule change | Owner/Admin |
| Scanner error | Admin/DevOps |

Waitlist onsite: panitia checks status but never promises a seat before Admin/Owner approval — only Admin promotes, per rule.

## Finance / Bendahara SOP

Dashboard queues: Belum Bayar, Pending Verification, Rejected Proof, Need Manual Check, Expiring Seat Lock, Paid After Reminder, No Response, Refund Pending — matches [RBAC & Privacy Rules § Payment follow-up](rbac-privacy.md#payment-follow-up--manual-reminder-flow) exactly, confirming the SOP and the platform's queue design are in sync.

Verify payment flow: open Pending Verification → check proof/reference/nominal/name → approve or reject (reason required on reject) → system updates status → audit log. Refund flow: check policy → check status → request approval if needed → mark refund_pending/refunded/rejected → audit log. Export restricted to finance report, payment follow-up report, and refund report only — always logged, links should expire.

## Payment Support / WA Admin SOP

Ticket issue flow: participant reports missing ticket → search by name/WA/email/ticket code → minimally confirm identity → resend → mark case resolved. Payment reminder flow: open reminder queue → copy template → japri (manual WhatsApp) → mark result → escalate proof/payment issues to Finance (Support cannot verify payment themselves).

Tone guidance: warm, polite, short, no pressure, **never share sensitive data in a public/group chat** — a specific operational risk worth remembering (WA groups are a common support channel here).

## Content / Media SOP

Official Recap flow: event completed → draft → check speaker quote/material consent → review with Admin/Owner if needed → publish. Community Highlights flow: participant submits/tags link → content reviews → check consent/safety → add caption/metadata → optionally upload a compressed thumbnail → publish or reject. Takedown flow: receive request → **hide content first if sensitive** (before review, not after) → review with owner/requester → remove or restore → record moderation note. Storage discipline: no free participant upload in MVP, official media always compressed, story snapshots only by admin/content with consent.

## MC & Speaker Guide

Restates [Speaker & MC Directory](speaker-mc-directory.md)'s access boundaries (no participant raw list/WA/email/payment/private notes for either role) plus a simple before/during/after checklist: review brief/audience/rundown/Q&A before; follow rundown and coordinate changes with panitia/admin during; approve quotes/material and review feedback aggregate after.

## Volunteer Scanner Guide

Scan result meanings and required action:

| Result | Meaning | Action |
|---|---|---|
| Valid | Correct ticket | Let participant enter |
| Already Used | Ticket already scanned | Call Panitia |
| Invalid | Wrong QR/ticket | Call Panitia |
| Wrong Event | Ticket for a different event | Call Panitia |
| Pending Payment | Payment not cleared | Call Panitia/Finance |
| Waitinglist | Not yet confirmed | Call Panitia |

If scanner fails: check internet → try manual ticket code → call Panitia → **never photograph participant data** as a workaround.

## Incident Runbook

The one genuinely new document in this set — an operational response runbook not covered anywhere else in the wiki:

| Incident | First steps |
|---|---|
| WA/email failed | Check notification log → check provider response → retry if safe → support does manual resend/japri → mark incident if widespread |
| Scanner down | Check internet/device → manual ticket code input → store offline queue locally if available → escalate to Admin/DevOps → reconcile attendance post-event |
| Payment callback failed | Check callback log → check transaction reference → mark need-manual-check → DevOps retries job if safe → Finance audits manual correction |
| API/database error | Check API health → check error logs → identify affected module → rollback if deployment-related → notify operational admin if an event is impacted |
| Wrong role access | Revoke incorrect role → check audit log → check what was accessed → notify Owner/Super Admin if sensitive → fix the role-assignment policy itself |
| Storage almost full | Check usage → identify temp/export/large files → clean temp files → compress official media → review upload policy |

Public communication during an impacted event: Owner/Admin decides the message, Support sends it to participants, avoid technical jargon, always state the next action clearly.

Note the runbook assumes a `notification log` exists ("Check notification log" is step 1 for WA/email failures) — but [tj-api Notifications § Confirmed gap](tj-api-notifications.md#confirmed-gap-no-persisted-notification-log) establishes that no such persisted log actually exists in `tj-api`. This is a real operational gap: the documented incident response for the most common failure mode assumes tooling that isn't built yet. Worth flagging to whoever owns on-call/incident response.

## Participant FAQ

Short answers for common participant questions: how to register, what the ticket contains (QR, keep the link), what to do if a ticket doesn't arrive (contact support, can be resent), how waitlist promotion works, payment/infaq status meanings, that notes are private (unreadable by admin/panitia/finance/MC/speaker/partner as normal workflow), that Moments submissions are reviewed before publishing, that cancellation/refund follows per-event policy, and a one-line privacy statement (data used for admin/ticketing/reminders/check-in/event comms only).

## Related

- [Actors & Roles](../entities/actors-roles.md)
- [RBAC & Privacy Rules](rbac-privacy.md)
- [tj-api Notifications](tj-api-notifications.md) — the notification-log gap this runbook assumes doesn't exist
- [Risk Register](risk-register.md)
