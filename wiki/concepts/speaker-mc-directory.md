---
title: Speaker & MC Directory, Rundown, Community Collaboration
type: concept
tags: [speaker, mc, rundown, partner, community, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Speaker & MC Directory, Rundown, Community Collaboration

Positions speakers and MCs as a **community growth asset**, not just event attributes — the platform retains their history so Owner can answer "who should we book again, and for what?" (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Speaker & MC Directory

**Basic profile:** name, role (Speaker/MC/Host/Moderator/Teacher/Trainer), photo, bio, topics, social links, collaboration contact (optional, consent-gated), public visibility (public/private/reviewed).

**Event history:** event name/date, role in event, theme, aggregate audience size, format (offline/online/hybrid), community (Terang Jakarta/partner), documentation link if approved, aggregate feedback summary.

**Internal review (Owner/Admin only, never public):** audience fit, communication style, strengths, "watch out" notes, reuse recommendation, optional internal rating, reviewer identity.

Public Portfolio (public/partner-facing, requires consent) is a strictly separate surface from Internal Review (Owner/Admin only, used to decide who to book next).

## Rundown

Operational tool for owner/admin/panitia/MC/speaker — not participant-facing (participants see only a light schedule if the event page enables it).

**Contents:** time, agenda title, segment type (opening/materi/Q&A/break/closing/sponsor mention), PIC, MC cue, speaker cue, panitia internal notes, visibility (internal/MC/speaker/public summary).

**Access:** Owner/Admin create/edit/publish; Panitia view/edit within assigned event; MC views rundown + cues + speaker intro, no PII; Speaker sees own session slot/topic/Q&A slot/material cue; Participant sees light schedule only if enabled; Partner sees public summary only if approved. Rundown changes after publish are audit-logged.

## MC dashboard

**Can see:** event brief, rundown, speaker profile, aggregate audience snapshot, aggregate check-in count, curated questions, MC cue notes, previous event summary, panitia notes for MC.

**Cannot see:** participant phone/email, raw participant list, private notes, payment details, internal admin/export.

## Speaker portal

Uses a magic link (no complex account needed). **Can see:** event brief, audience aggregate, curated/top-voted questions, material upload (with consent control), post-event feedback summary, own public profile preview. **Cannot see:** participant PII, private notes, finance, raw exports, internal review notes about themselves (unless owner decides to share).

## Community collaboration — staged rollout

| Stage | Name | Description | Access |
|---|---|---|---|
| 1 | Internal Only | Terang Jakarta internal only | Full internal access |
| 2 | Partner Event | Other communities co-host in Terang events | No full dashboard |
| 3 | Community Profile | Partner gets a curated public profile + collaboration history | Public profile |
| 4 | Limited Community Workspace | Select communities manage their own events | Scoped dashboard |
| 5 | Multi-Community Platform | Many communities have their own workspace | Mature governance required |

Stage 2 partner rules: partners may appear as co-host/collaborator/supporting community/venue partner; partners never automatically get participant raw data, WA/email, finance, private notes, or admin config; partners may get public event recap, aggregate attendance, public documentation, and agreed collaboration summaries.

## Deferred decisions

Speaker/MC marketplace, external booking, pricing/fee management, community self-service workspace, and public speaker/MC rating are all explicitly deferred until the directory/internal review stabilizes, payment matures, governance is ready, and (for public rating) ethics/moderation is worked out.

## Related

- [Actors & Roles](../entities/actors-roles.md)
- [RBAC & Privacy Rules](rbac-privacy.md)
- [Official Recap & Community Highlights](official-recap-community-highlights.md)
- [Risk Register](risk-register.md) — R-014 (speaker/MC brief–rundown desync)
