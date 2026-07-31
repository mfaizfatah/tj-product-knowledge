---
title: Notes Experience (Hybrid Notes)
type: concept
tags: [notes, participant-experience, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Notes Experience (Hybrid Notes)

Product decision on how participants take notes about events on [Terang Jakarta Digital Platform](../entities/terang-jakarta-digital-platform.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Core decision: hybrid notes

Notes must **not** be a heavy in-app editor (no Notion/Canva/Docs-style tooling — participants already have their own tools). Notes must also **not** be *only* an external link, because third-party links (IG Story, Google Docs, Notion) can vanish, expire, go private, or break — leaving the app's history empty.

Baseline: participants write a lightweight in-app title + summary/excerpt (always retained), and may optionally attach an external note link as a supplementary reference — never the sole source of history.

## Why not upload-free files/images for MVP

Storage cost (Cloudflare R2), file-size burden, moderation difficulty, inconsistent public-wall design, inappropriate-content risk, and poor searchability. Upload stays reserved for official content (flyers, speaker photos, official material PDFs, admin/content-team documentation) — not free participant note uploads.

## MVP scope

In MVP: private text note, note title & summary (mandatory), external note link, edit/delete, visibility private/shared (default PRIVATE). Deferred (P2): broken-link indicator, 9:16 share/reflection card, PNG download. Not MVP: public notes wall (needs moderation), participant image/PDF upload, AI rewrite, direct Instagram API publish.

## Data model (conceptual)

```
notes: id, participant_id, event_id, title, summary, content, external_note_url,
       external_link_status (UNKNOWN|AVAILABLE|BROKEN|PRIVATE_OR_RESTRICTED),
       visibility (PRIVATE|SHARED|PUBLIC_REVIEWED), share_card_generated_at, timestamps
```

## Historical rule

Even if the external link disappears, the app must still show: event name, event date, note title, note summary/excerpt, and a link-unavailable status. This keeps the Profile page's history meaningful independent of third-party link rot.

## Visibility rules

| Visibility | Meaning | Access |
|---|---|---|
| PRIVATE (default) | Only the participant | Participant only |
| SHARED | Participant opts to share to same-event community | Same-event participants + moderation |
| PUBLIC_REVIEWED (future) | Public after review | Public if approved |

Owner/admin can never read private notes (ties to [RBAC & Privacy Rules](rbac-privacy.md)). Aggregate dashboards may show note *counts*, never content. Notes/share cards must never contain QR ticket, ticket code, WA/email, or other sensitive data.

## Share/reflection card baseline

9:16 format for IG/WA Story, premium and minimal in style ("not too AI"), optional (never forced), can hide/show participant name. Safe content: note excerpt, event name/date, brand, optional participant name/tagline. Never included: QR ticket, ticket code, phone number, email, payment status, check-in data.

## UI naming decision

Main menu: **Catatan**. Share-card feature: **Reflection Card**. Light copy: "Simpan pelajaran kecil dari event ini."

## Gate: when can a public notes wall open?

Only once private notes are stable, a moderation flow exists, report/hide flow exists, privacy copy is clear, admin/content is ready to monitor, and there's no PII leak risk. Until then: private notes + summary + external link + manual share only.

## Related

- [Official Recap & Community Highlights](official-recap-community-highlights.md) — the other two note-adjacent content types
- [RBAC & Privacy Rules](rbac-privacy.md)
- [Risk Register](risk-register.md) — R-012 (external notes/material link loss)
