# Feature: Authentication

## 1. Overview

Authentication covers user registration, login (email/password), stateless token refresh, logout, and service-to-service API key validation. Google SSO is documented separately in [google-sso.md](google-sso.md).

All users start with role `USER`. Admin accounts are seeded directly or promoted via a CLI/migration.

**MVP simplifications:**
- Refresh token is a **stateless JWT** — not stored in DB. No `refresh_tokens` table.
- API keys are stored in **environment variables** — not in DB. No `api_keys` table.

### Middleware (implemented)

| Endpoint | Middleware |
|----------|------------|
| `POST /auth/register` | `X-Api-Key` |
| `POST /auth/login` | `X-Api-Key` |
| `POST /auth/refresh` | `X-Api-Key` |
| `POST /auth/logout` | `Authorization: Bearer` (access JWT) |
| `GET /admin/*` (future) | Bearer + `role == ADMIN` |

### Code layout

| Layer | Path | Files |
|-------|------|-------|
| HTTP | `internal/delivery/http/auth/` | `handler.go`, `usecase.go` (consumer `Usecase` interface) |
| HTTP (shared) | `internal/delivery/http/` | `router.go`, `router_builder.go`, `middleware/` |
| Usecase | `internal/usecase/auth/` | `usecase.go` (struct + `UserRepository` interface), `register.go`, `login.go`, `refresh_token.go`, `generate.go`, `builder.go` |
| Repository | `internal/repository/auth/` | `repository.go`, `builder.go` |
| Domain | `internal/domain/auth/` | `entity.go` only |
| App wiring | `internal/app/` | `builder.go`, `app.go` |
| Bootstrap | `cmd/main.go` | Config load → app builder → HTTP server |

---

## 2. User Registration

**Endpoint:** `POST /api/v1/auth/register`

**Auth:** `X-Api-Key` required

### Request Body
```json
{
  "email": "user@example.com",
  "password": "minimum8chars",
  "full_name": "Nama Lengkap",
  "phone_number": "+6281234567890"
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `email` | Yes | Valid email format |
| `password` | Yes | Minimum 8 characters |
| `full_name` | Yes | Stored in `user_profiles` |
| `phone_number` | Yes | E.164 format (e.g. `+6281234567890`); stored in `user_profiles` |

### Process
1. Validate: email format, password ≥ 8 chars, full_name required, `phone_number` E.164 (`pkg/phone`)
2. `sqlc: GetUserByEmail` → 409 if email already exists
3. `bcrypt.GenerateFromPassword(password, 12)` → store hash
4. `sqlc: CreateUser` (role = USER, auth_provider = EMAIL)
5. `sqlc: CreateProfile` (full_name + phone_number from request)
6. `jwt.GenerateAccessToken(user_id, role)` — 15 min expiry, `type: "access"`
7. `jwt.GenerateRefreshToken(user_id, role)` — 7 day expiry, `type: "refresh"` (signed JWT, not stored)

### Response — 201
```json
{
  "message": "registered",
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "role": "USER"
    },
    "token": {
      "access_token": "<jwt, 15min>",
      "refresh_token": "<jwt, 7days>"
    }
  }
}
```

---

## 3. Login (Email/Password)

**Endpoint:** `POST /api/v1/auth/login`

**Auth:** `X-Api-Key` required

### Request Body
```json
{
  "email": "user@example.com",
  "password": "minimum8chars"
}
```

### Process
1. `sqlc: GetUserByEmail` → 401 if not found or `deleted_at IS NOT NULL`
2. `bcrypt.CompareHashAndPassword` → 401 if mismatch
3. Check `is_active = true` → 403 if deactivated
4. `jwt.GenerateAccessToken` + `jwt.GenerateRefreshToken`

### Response — 200
```json
{
  "message": "login",
  "data": {
    "user": { "id": 1, "email": "...", "role": "USER" },
    "token": {
      "access_token": "<jwt>",
      "refresh_token": "<jwt>"
    }
  }
}
```

---

## 4. Admin Login

Same endpoint (`POST /api/v1/auth/login`) — no separate admin endpoint. The JWT claims contain `role: "ADMIN"` for admin users.

Admin accounts are seeded or promoted via:
```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'admin@terangjakarta.org';
```

---

## 5. Token Refresh

**Endpoint:** `POST /api/v1/auth/refresh`

**Auth:** `X-Api-Key` required

Both access and refresh tokens are JWTs. The refresh token contains `user_id` and `role` in its claims.

### Request Body
```json
{ "refresh_token": "<jwt>" }
```

### Process
1. `jwt.ValidateClaims(refresh_token)` — verify signature, expiry, and `type == "refresh"`
2. 401 if invalid, expired, or wrong type
3. `sqlc: GetUserByID(claims.user_id)` — ensure user still exists and is active
4. `jwt.GenerateAccessToken(user_id, role)` — issue new 15-min access token
5. Optionally issue new refresh token (rotation) — up to implementation preference

### Response — 200
```json
{
  "message": "token refreshed",
  "data": {
    "token": {
      "access_token": "<new_jwt>",
      "refresh_token": "<new_jwt>"
    }
  }
}
```

### Trade-off
Stateless refresh tokens cannot be revoked server-side before expiry. Logout is a client-side operation. This is an accepted MVP trade-off — if a refresh token is stolen, it remains valid until its 7-day expiry. Server-side revocation (DB-backed refresh tokens) can be added post-MVP if required.

---

## 6. Logout

**Endpoint:** `POST /api/v1/auth/logout`

**Auth:** Bearer token required

### Process
- Server returns 200. There is no server-side token revocation in MVP.
- Client is responsible for discarding both `access_token` and `refresh_token` from storage.
- Access token expires naturally in ≤ 15 minutes.
- Refresh token expires naturally in ≤ 7 days.

### Response — 200
```json
{ "message": "Logout successful" }
```

> Note: If server-side revocation is needed post-MVP, add a `refresh_tokens` table (see ADR-003).

---

## 7. x-api-key Authentication (Service-to-Service)

**Header:** `X-Api-Key: <key>`

### How it Works
1. Middleware reads the `X-Api-Key` header
2. Compares value directly against `config.APIKey` (loaded from `API_KEY` env var)
3. Multiple keys: `API_KEY` can be comma-separated; middleware checks membership
4. Returns 401 if header is missing or value does not match

### Protected endpoints

`register`, `login`, and `refresh` require a valid `X-Api-Key` header. Mobile apps and trusted backends include the key on every auth request.

### Configuration

Loaded from `config.json` → `api_keys` array (or comma-separated in deployment env mapping):

```json
{
  "api_keys": ["your-mobile-app-key"]
}
```

### Trade-off
Keys are in plaintext in env vars (not SHA-256 hashed as in the original plan). This is simpler for MVP. Ensure `.env` is never committed and production secrets are injected via a secrets manager.

---

## 8. JWT Token Structure

Both access and refresh tokens are signed JWTs (HS256). Claims:

```json
// Access token claims
{
  "user_id": 1,
  "email": "user@example.com",
  "role": "USER",
  "type": "access",
  "exp": 1718000000,
  "iat": 1717999100
}

// Refresh token claims
{
  "user_id": 1,
  "role": "USER",
  "type": "refresh",
  "exp": 1718604900,
  "iat": 1717999100
}
```

The `type` claim is validated in middleware — access tokens are rejected on the refresh endpoint and vice versa.

---

## 9. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 400 | `validation_error` | Missing/invalid fields (including invalid `phone_number` format) |
| 401 | `invalid_credentials` | Wrong email or password |
| 401 | `invalid_token` | Expired, malformed, or wrong token type |
| 403 | `account_inactive` | User is deactivated |
| 409 | `email_already_exists` | Registration with duplicate email |

---

## 10. Acceptance Criteria

- [x] Registration creates a user + profile (with `phone_number`) and returns a JWT pair (both access and refresh are JWTs)
- [x] Registration without `phone_number` or with invalid E.164 returns 400
- [x] Duplicate email returns 409
- [x] Login with wrong password returns 401
- [x] Refresh with valid refresh JWT issues new access token
- [x] Refresh with an access token (wrong type) returns 401
- [x] Expired refresh token returns 401
- [x] Logout returns 200 (client discards tokens)
- [x] x-api-key with unknown key returns 401 on register/login/refresh
- [x] x-api-key with correct config key allows register/login/refresh
- [ ] Admin user receives `role: "ADMIN"` in JWT claims (requires seeded admin user)

---

## Bugs

| ID | Ringkasan | Severity | Status | Issues |
|----|-----------|----------|--------|--------|
| BUG-1 | Logout redirect ke 0.0.0.0:3000 alih-alih home (staging) | medium | OPEN | apps#16, fe#72 |

### BUG-1: Logout Redirect ke 0.0.0.0:3000 Alih-alih Home (Staging) — `OPEN`

- **Severity:** medium
- **Reported:** 2026-06-21
- **Resolved:** —
- **Issues:** [apps#16](https://github.com/TQCDEV/terangjakarta-apps/issues/16), [fe#72](https://github.com/TQCDEV/terangjakarta-web-frontend/issues/72)

**Summary:** Di environment staging, setelah user logout, browser diarahkan ke `http://0.0.0.0:3000` (alamat bind server) alih-alih kembali ke halaman home (`/`). `0.0.0.0` bukan alamat yang bisa di-resolve browser sehingga user mendarat di halaman error/blank. Endpoint logout backend sudah benar (200, tanpa redirect server-side per §6) — masalah murni di redirect sisi frontend. Dikonfirmasi staging-only (production tidak terdampak).

**Steps to Reproduce:**
1. Buka aplikasi web di environment staging.
2. Login sebagai user.
3. Klik Logout.

**Expected:** User diarahkan kembali ke halaman home (`/`) di domain staging yang benar.
**Actual:** Browser diarahkan ke `http://0.0.0.0:3000`, halaman gagal dimuat / blank.

**Root Cause / Scope:**
- BE: Tidak terdampak. `POST /auth/logout` tetap 200 tanpa redirect (auth.md §6).
- FE: Redirect post-logout kemungkinan memakai absolute URL dari env base URL (`NEXT_PUBLIC_*_URL` / `NEXTAUTH_URL`) yang di staging ter-set ke `http://0.0.0.0:3000`, atau dibangun dari `host` header request. Perbaikan: pakai path relatif (`/`) / `window.location.origin` dan betulkan env base URL staging.

**Progress:**
- 2026-06-21: Issue dibuat (parent apps#16, child fe#72).
