---
title: Actors & Roles
type: entity
tags: [rbac, roles, dashboards, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Actors & Roles

Catalog of every actor on the [Terang Jakarta Digital Platform](terang-jakarta-digital-platform.md), their scope, and the dashboard/queue they need to actually want to use the app. Full permission-level detail (what each role can/can't see) is in [RBAC & Privacy Rules](../concepts/rbac-privacy.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Access principles

1. Each role sees only the data it needs for its job.
2. Participant data is never opened broadly to MC, speaker, volunteer, or partner community.
3. MC/speaker may see historical/event context only as summary/portfolio/aggregate — never raw participant data.
4. Participant notes are private by default; owner/admin cannot read them without explicit participant consent.
5. Sensitive actions require an audit log entry.

## Actor catalog

| Actor | Main responsibility | Scope |
|---|---|---|
| Super Admin | Recovery, system config, emergency access | All systems; break-glass only, not daily ops |
| Owner / Program Owner | Event decisions, dashboard, growth, speaker/MC review | Own program/event |
| Admin Event | Creates and manages events | Event operational dashboard |
| Panitia / PIC Event | Event-day operations, scanner, waitinglist, issue handling | Assigned event |
| Volunteer Scanner | Scan QR / manual code entry | Scanner only |
| MC / Host | Rundown, cue, audience snapshot, curated Q&A, historical event context | Limited MC dashboard |
| Speaker / Pembicara | Event brief, audience aggregate, questions, material, feedback | Speaker portal / magic link |
| Participant / Peserta | Register, ticket, attend, notes, material, history | Own profile / OTP session |
| Finance / Bendahara | Infaq/payment/refund/export | Finance data, not full PII |
| Content / Media Admin | Materials, recap, documentation, public notes moderation | Content module |
| Community Support / WA Admin | Help participants, failed tickets, FAQ, manual comms | Limited support dashboard |
| Partner Community Admin | Future co-host/partner events | Limited to collaboration events |
| DevOps Admin | Deployment, monitoring, backup, incidents | Technical only, no business data use |
| Auditor / Read-Only Management | Oversight | Read-only audit/access log, no edit |

## Dashboard design principle

```
1 role = 1 primary work need
1 dashboard = 1 primary action
Sensitive data only appears when the role needs it
Participant dashboard: light, experience-oriented
Operational dashboards: task/queue-oriented
Owner dashboard: decision-oriented
Technical dashboard: incident-oriented
```

## Dashboard summary by actor

| Actor | Dashboard focus | Cannot see |
|---|---|---|
| Participant | Home (active events, CTA), Event list, Ticket/QR, Moments (recap/highlights/curated Q&A), Profile (history, notes, material) | — (own data only) |
| Owner/Executive | Event overview, registration funnel, attendance rate, waitinglist demand, community growth, finance summary, speaker/MC performance, content performance, risk/issue queue | Private notes |
| Admin Event | Event setup checklist, registration monitor, ticket delivery, waitinglist manager, rundown manager, check-in monitor, Q&A moderation, issue queue | — |
| Panitia/PIC | Today's event, participant search (masked), manual check-in request, waitinglist onsite, rundown hari-H, check-in summary, Q&A pending, issue notes | Full finance report, private notes, cross-event export |
| Volunteer Scanner | Scan QR, manual code input, scan result, sync status, escalate | Full participant list, WA/email, payment, export, notes, finance |
| MC/Host | Event brief, rundown, MC script/cue notes, curated Q&A, speaker info, moments/recap cue | Participant raw list, WA/email, payment, private notes, export |
| Speaker | Event brief, audience aggregate, curated Q&A, material upload, quote approval, feedback summary, own profile preview | Participant raw data, WA/email, finance, private notes |
| Finance/Bendahara | Payment summary, Belum Bayar (unpaid), pending verification, rejected proof, need manual check, expiring seat lock, paid after reminder, no response, refund pending, finance export | Event content, rundown, check-in, private notes, Q&A detail (except public/curated) |
| Payment Support/WA Admin | Ticket search, resend, payment reminder queue, support case, escalation, follow-up history | Verify payment, refund, export, private notes |
| Content/Media | Official recap draft, community highlights pending, takedown requests, material consent, documentation upload, quote bank, template cards | Private notes, raw participant export |
| Partner Community | Collaboration event, public recap, aggregate attendance, public documentation, public speaker/MC profile | Raw participant data, WA/email, finance, private notes, internal review, raw export |
| Super Admin | System config, role & access, audit log, data recovery, notification health, storage monitor, security alerts | — (full access, but every action is audited) |
| DevOps/Developer | API health, notification jobs, scanner error, payment callback log, deployment status, database health, incident log | Should not use technical access for daily business ops |
| Auditor/Read-Only | Sensitive action log, export log, payment verification log, access log, change history, read-only reports | Any edit action |

## Operational queue baseline per actor

Each operational role needs a queue/filter, not just a generic dashboard:

| Role | Queue |
|---|---|
| Owner | Pending publish, at-risk events, high waitinglist, payment issue summary, content awaiting approval |
| Admin Event | Pending registration issue, duplicate registration, waitinglist, failed ticket resend, incomplete rundown, check-in issue |
| Panitia/PIC | Today's event, check-in problem, manual check-in request, onsite waitinglist, rundown change, Q&A pending moderation |
| Volunteer Scanner | Scan queue, failed scan, duplicate scan warning, offline/sync pending |
| MC | Current event brief, latest rundown, curated Q&A, cue update |
| Speaker | Upcoming event brief, curated Q&A, pending material upload, quote/material approval |
| Finance | Belum bayar, pending verification, rejected proof, expiring seat lock, need manual check, refund pending, paid after reminder |
| Payment Support | Need reminder, no response, ticket resend request, payment escalation to finance |
| Content | Official recap draft, highlight pending review, takedown request, material consent pending, documentation pending upload |
| Participant | Upcoming ticket, pending payment, waitinglist status, submitted moments pending review, saved notes/material |
| Partner | Collaboration event summary, public recap, agreed aggregate report |
| DevOps | Failed notification jobs, API error spike, scanner error, payment callback error, deploy/rollback status |
| Auditor | Sensitive action log, export log, role change log, payment verification log |

## Edit authority: Panitia specifically

Panitia may edit without approval: time, operational description, quota (if delegated), event-specific operational notes, internal rundown.

Panitia may **not** edit without Owner approval: main date, main location, primary speaker/MC, payment settings, event type, official live link, public cancellation notice.

## Related

- [Terang Jakarta Digital Platform](terang-jakarta-digital-platform.md)
- [RBAC & Privacy Rules](../concepts/rbac-privacy.md)
- [Speaker & MC Directory](../concepts/speaker-mc-directory.md)
- [Quality Gate](../concepts/quality-gate.md)
