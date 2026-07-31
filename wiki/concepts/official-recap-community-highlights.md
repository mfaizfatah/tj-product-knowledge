---
title: Official Recap & Community Highlights
type: concept
tags: [content, recap, community, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-master-business-architecture.md]
---

# Official Recap & Community Highlights

Post-event content model, distinct from participant-owned [Notes Experience](notes-experience.md) (see [source](../sources/2026-07-31-master-business-architecture.md)).

## Three content categories

| Type | Owner | Function | Default |
|---|---|---|---|
| Private Notes | Participant | Personal notes | Private |
| Official Recap | Event organizer/panitia/content team | Official event summary | Published by admin |
| Community Highlights | Participants, curated by panitia | Social proof, moments, social-media tags, promotion | Review-first |

Official Recap and Community Highlights are never a substitute for private notes — private notes stay participant-owned and unreadable by owner/admin.

## Official Recap

Suggested contents: material summary, speaker's key points, curated official quotes, material/documentation links, selected Q&A, a small post-event practice/action, invitation to the next event.

Acceptance: owner/admin/content can create per event; can publish/unpublish; appears on post-event page and/or Moments; never pulls from private notes; material/documentation links follow speaker/content consent.

## Community Highlights

Flow: participant posts on IG/TikTok/LinkedIn and tags Terang Jakarta or submits a link → panitia/content reviews → published as a Community Highlight → other participants can view/like.

MVP: admin manually inputs social links + manual caption/summary (for historical durability even if the link dies), limited compressed thumbnails (admin/content only, not free participant upload). Deferred (P2): participant link submission with pending-review status, likes. Not MVP: comments (moderation risk), free user upload, auto Instagram API import.

## Link vs. snapshot rule

| Content | Baseline |
|---|---|
| IG Story | Link can vanish in 24h; panitia may upload a compressed snapshot with permission if permanence is wanted |
| IG Post/TikTok/LinkedIn | Store link + caption + metadata |
| Canva/Notion/GDocs | Store link + title + summary; access can change |
| Official documentation | Admin/content uploads to R2 if needed |

Minimum stored metadata: `event_id, source_type, source_url, title, caption, account_name, thumbnail_url (optional), status, like_count, created_at, updated_at`.

## Like rule

1 user = 1 like per highlight; unlike allowed; like count shown as aggregate; no comments in MVP.

## Moderation & consent

Highlights never auto-publish without review. Content sourced from a participant's story/post needs consent or a clear opt-in/tag policy. Content admin can hide/unpublish on takedown request. Never display phone number, email, QR ticket, ticket code, or payment info. Free commenting stays closed until moderation tooling is ready.

## Menu placement

```
Moments
├── Official Recap
├── Community Highlights
├── Q&A Terpilih (curated)
└── Dokumentasi
```

Private Notes stays under `Profile → Catatan`, separate from Moments.

## Related

- [Notes Experience](notes-experience.md)
- [Speaker & MC Directory](speaker-mc-directory.md) — quote/material approval flow
- [Risk Register](risk-register.md) — R-012 (external link loss), R-013 (recap SLA)
