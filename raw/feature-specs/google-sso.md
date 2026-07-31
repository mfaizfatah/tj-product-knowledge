# Feature: Google SSO (OAuth2)

## 1. Overview

Users can sign in with their Google account using the OAuth2 Authorization Code flow. The server handles the full redirect cycle — client applications only need to open a browser to the initiation URL and then handle the JWT pair returned at the end.

If a user previously registered with email/password using the same Google email, their accounts are linked automatically (no duplicate user created).

---

## 2. Flow Diagram

```
User clicks "Sign in with Google"
  → GET /api/v1/auth/google
    → generate state (random UUID, store in short-lived cookie)
    → redirect 302 to Google consent screen

User approves permissions on Google
  → Google redirects to /api/v1/auth/google/callback?code=<code>&state=<state>
    → validate state matches cookie
    → POST to Google token endpoint: exchange code for Google tokens
    → GET Google userinfo endpoint: email, name, sub (google_id)
    → Upsert user in DB (see Section 4)
    → generate TJ JWT pair
    → store refresh token
    → return 200 { access_token, refresh_token, user }
```

---

## 3. Initiation

**Endpoint:** `GET /api/v1/auth/google`

### Process
1. Generate a cryptographically random `state` string
2. Store `state` in a short-lived HTTP-only cookie (`oauth_state`, 5 minutes)
3. Build Google consent URL via `golang.org/x/oauth2` with scopes:
   - `openid`
   - `https://www.googleapis.com/auth/userinfo.email`
   - `https://www.googleapis.com/auth/userinfo.profile`
4. Redirect 302 to Google

### Response — 302 Redirect
No JSON body. The client browser follows the redirect to Google.

---

## 4. Callback

**Endpoint:** `GET /api/v1/auth/google/callback`

**Query Params:** `code`, `state`

### Process
1. Read `oauth_state` cookie; compare to `state` param → 400 if mismatch
2. `oauth2.Exchange(ctx, code)` → get Google OAuth2 token
3. `GET https://www.googleapis.com/oauth2/v2/userinfo` with token → get `{ id, email, name }`
4. User upsert logic (see Section 5)
5. `jwt.GenerateTokenPair(user_id, role)` → `sqlc: CreateRefreshToken`
6. Return 200 with JWT pair

### Response — 200
```json
{
  "message": "Login successful",
  "data": {
    "access_token": "<jwt>",
    "refresh_token": "<opaque>",
    "user": {
      "id": 1,
      "email": "user@gmail.com",
      "role": "USER",
      "full_name": "Nama dari Google"
    }
  }
}
```

---

## 5. User Upsert Logic

```
google_id (sub) provided by Google

1. sqlc: GetUserByGoogleID(google_id)
   → found: use existing user

2. sqlc: GetUserByEmail(email)
   → found: link google_id (sqlc: SetGoogleID(user_id, google_id))
             use this user

3. Neither found:
   → sqlc: CreateUser(email, auth_provider=GOOGLE, google_id=sub, role=USER)
   → sqlc: CreateUserProfile(user_id, full_name=google_name)
```

This ensures:
- Existing email/password users can seamlessly switch to Google login
- No duplicate accounts for the same email
- New users get a profile auto-populated with their Google display name

---

## 6. Configuration

All values loaded from environment variables:

| Variable | Description |
|----------|-------------|
| `GOOGLE_CLIENT_ID` | OAuth2 client ID from Google Cloud Console |
| `GOOGLE_CLIENT_SECRET` | OAuth2 client secret |
| `GOOGLE_REDIRECT_URL` | Must match exactly what's registered in Google Cloud Console, e.g. `http://localhost:8080/api/v1/auth/google/callback` |

**Google Cloud Console Setup:**
1. Create a project and OAuth2 credentials (type: Web Application)
2. Add authorized redirect URI: `<base_url>/api/v1/auth/google/callback`
3. Copy client ID and secret to `.env`

---

## 7. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 400 | `invalid_state` | `state` param does not match cookie |
| 400 | `missing_code` | `code` param absent |
| 502 | `google_exchange_failed` | Google token exchange failed |
| 502 | `google_userinfo_failed` | Could not fetch userinfo from Google |

---

## 8. Acceptance Criteria

- [ ] `GET /auth/google` redirects to Google consent screen with correct scopes
- [ ] State cookie is set as HTTP-only with 5-minute max-age
- [ ] State mismatch returns 400
- [ ] Successful callback returns a valid TJ JWT pair
- [ ] Google user with same email as existing email/password user gets `google_id` linked (not a new user created)
- [ ] Brand-new Google user gets a new user + profile created
- [ ] Profile `full_name` is populated from Google display name for new users
