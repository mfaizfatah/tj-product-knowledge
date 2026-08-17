---
title: tj-api Auth & Profile
type: concept
tags: [tj-api, auth, profile, terang-jakarta]
updated: 2026-07-31
sources: [../sources/2026-07-31-feature-specs.md]
---

# tj-api Auth & Profile

Authentication and user profile mechanics in `tj-api`, from `auth.md`, `google-sso.md`, `profile.md`, `invite-user.md` (see [source](../sources/2026-07-31-feature-specs.md)).

## Auth

Two login paths: email/password and Google OAuth2 (see below). Both issue a stateless JWT pair — **access token 15 min**, **refresh token 7 days** — with no `refresh_tokens` table (refresh tokens are self-contained signed JWTs, not DB-tracked). Logout is client-side only (discard tokens); there is no server-side revocation in MVP — an accepted trade-off, meaning a stolen refresh token stays valid until its natural 7-day expiry.

`register`/`login`/`refresh` additionally require an `X-Api-Key` header (plaintext key from env var, comma-separated for multiple keys) — this is a service-to-service gate on top of the eventual user JWT, meant to keep these endpoints from being hit by arbitrary clients.

All new users start as `role = USER`. Admin promotion is a manual SQL update (`UPDATE users SET role = 'ADMIN' WHERE email = ...`) — no self-service admin creation flow.

### Google SSO

Standard OAuth2 Authorization Code flow, server-handled end to end. User upsert logic on callback:
1. `google_id` already linked → use that user
2. No `google_id` match but email matches an existing (e.g. email/password) user → link `google_id` to that account, no duplicate created
3. Neither found → create a new user (`auth_provider = GOOGLE`) + profile auto-populated with the Google display name

This means a user can start with email/password and later "switch" to Google login on the same account transparently.

## Profile

One profile per user (`user_profiles`, `user_id UNIQUE`), created automatically at registration, permanent (no soft delete — cascades on user delete). Split across two UI pages: `/my/profile` (Data Diri: name, phone, gender, DOB, occupation, bio, referral source) and `/my/profile/address` (Alamat Domisili: full Indonesian administrative address, cascading province→regency→district→village comboboxes backed by [Master Data](tj-api-admin-ops.md#master-data)).

`is_completed` is `true` only when **six** specific fields are all filled: `full_name`, `phone_number`, `gender`, `date_of_birth`, `occupation`, `regency_id`. Everything else (bio, photo, referral source, district/village/street) is optional and doesn't affect completeness — this is the actual precise definition of "basic profile" referenced in [Feature Baseline § Open questions](feature-baseline.md#open-questions--recommended-defaults-not-yet-locked), and it's richer than the master baseline's vague "basic only" language implied.

Address name fields (`province_name`, `regency_name`, etc.) are denormalized into `user_profiles` alongside their IDs — backend auto-fills these from the master data DB on save, so `GET /profile` never needs a cross-database join at read time. Frontend only ever sends IDs.

## Batch user invite (admin-driven onboarding)

A two-day manual flow for importing participants from a Google Form spreadsheet, distinct from self-registration:

```
D+1: admin POSTs a JSON array of {email, full_name, phone_number}
     → accounts created with a random temp password, must_change_password = true
     → no email sent yet
D+2: admin triggers /admin/users/send-credentials
     → password re-generated, hashed, emailed to every user who hasn't received credentials yet
User: logs in with the emailed password → forced to change password → must_change_password cleared
```

Duplicate emails on import are silently skipped (`skipped_emails` in the response, not an HTTP error). This exists because community onboarding in practice starts from a Google Form, not self-serve signup — worth remembering when reasoning about "is login required" (yes, per the resolved [open question](feature-baseline.md#open-questions--recommended-defaults-not-yet-locked)), since this flow shows login is required but *account creation* doesn't have to be self-service.

## Related

- [Feature Baseline](feature-baseline.md) — resolved open questions this profile model informs
- [Backend Implementation Status](backend-implementation-status.md)
- [Master Data](tj-api-admin-ops.md#master-data) — region/occupation reference data backing the address form
- [tj-api Error Code Glossary](tj-api-error-codes.md) — every auth/profile endpoint error code
