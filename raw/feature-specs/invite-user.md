# Batch User Import (Manual dari Google Form Sheet)

## Context

Admin melakukan import manual data peserta dari Google Form Sheet ke sistem. Flow dua hari:

- **D+1 (manual):** Admin `POST` JSON array peserta → sistem batch-buat akun, generate password sementara, set `must_change_password = true`. Email **belum** dikirim.
- **D+2 (manual):** Admin trigger send-credentials → sistem re-generate password baru, update hash, kirim email ke semua user yang belum dapat email.
- **User:** Login dengan password dari email, diarahkan ganti password (berdasarkan flag), lalu `must_change_password` di-set `false`.

Auth: **JWT + Admin** untuk kedua endpoint admin.

---

## API Design

### POST /api/v1/admin/users/import
**Auth:** JWT + Admin

Request:
```json
[
  { "email": "budi@gmail.com",  "full_name": "Budi Santoso", "phone_number": "081234567890" },
  { "email": "siti@gmail.com",  "full_name": "Siti Rahayu",  "phone_number": "082123456789" }
]
```

Response 200:
```json
{
  "message": "Import completed",
  "data": {
    "created": 8,
    "skipped": 2,
    "skipped_emails": ["existing@example.com"]
  }
}
```

---

### POST /api/v1/admin/users/send-credentials
**Auth:** JWT + Admin

Kirim email ke semua user yang `credentials_sent_at IS NULL AND must_change_password = TRUE`. Tidak butuh request body.

Response 200:
```json
{
  "message": "Credentials sent",
  "data": { "sent": 8, "failed": 0 }
}
```

---

### PUT /api/v1/auth/change-password
**Auth:** JWT (user biasa)

Request:
```json
{ "current_password": "TempAbc123", "new_password": "MyNewPass456" }
```

Response 200:
```json
{ "message": "Password changed" }
```

---

### Login response (perubahan kecil)
Tambah field `must_change_password: true/false` di data login → frontend redirect ke halaman ganti password jika `true`.

---

## Migration

`migrations/20260519000002_add_user_invite_fields.up.sql`
```sql
ALTER TABLE users
  ADD COLUMN must_change_password BOOLEAN NOT NULL DEFAULT FALSE,
  ADD COLUMN credentials_sent_at  TIMESTAMPTZ NULL;
```

`migrations/20260519000002_add_user_invite_fields.down.sql`
```sql
ALTER TABLE users
  DROP COLUMN IF EXISTS must_change_password,
  DROP COLUMN IF EXISTS credentials_sent_at;
```

---

## SQL Queries — `internal/db/queries/invite.sql`

```sql
-- name: ListUsersPendingCredentials :many
SELECT id, email, full_name FROM users
JOIN user_profiles ON user_profiles.user_id = users.id
WHERE users.credentials_sent_at IS NULL
  AND users.must_change_password = TRUE
  AND users.deleted_at IS NULL;

-- name: UpdatePasswordAndMarkSent :exec
UPDATE users SET
  password_hash       = $2,
  credentials_sent_at = NOW(),
  updated_at          = NOW(),
  updated_by          = $3
WHERE id = $1;

-- name: ClearMustChangePassword :exec
UPDATE users SET
  must_change_password = FALSE,
  updated_at           = NOW(),
  updated_by           = $2
WHERE id = $1;
```

---

## Files to Create

| File | Keterangan |
|------|------------|
| `migrations/20260519000002_add_user_invite_fields.up.sql` | Tambah 2 kolom ke users |
| `migrations/20260519000002_add_user_invite_fields.down.sql` | Rollback |
| `internal/db/queries/invite.sql` | 3 sqlc queries di atas |
| `internal/usecase/auth/import_users.go` | Loop per user: normalize phone, cek duplikat, bcrypt random password, CreateWithProfile; kumpulkan created/skipped |
| `internal/usecase/auth/send_credentials.go` | ListPendingCredentials → per user: generate password baru, bcrypt, UpdatePasswordAndMarkSent, fire-and-forget email |
| `internal/usecase/auth/change_password.go` | Verify current_password (bcrypt), bcrypt new, UpdatePassword, ClearMustChangePassword |

---

## Files to Modify

| File | Perubahan |
|------|-----------|
| `internal/domain/auth/entity.go` | Tambah `MustChangePassword bool` ke `User`; tambah `ImportItem`, `ImportResult`, `ChangePasswordInput` |
| `internal/repository/auth/repository.go` | Tambah method: `ListPendingCredentials`, `UpdatePasswordAndMarkSent`, `ClearMustChangePassword`; extend interface |
| `internal/usecase/auth/usecase.go` | Tambah 3 method ke `UserRepository` interface; tambah `ImportUsers`, `SendCredentials`, `ChangePassword` ke usecase struct |
| `internal/delivery/http/auth/usecase.go` | Tambah ke `Usecase` interface: `ImportUsers`, `SendCredentials`, `ChangePassword` |
| `internal/delivery/http/auth/handler.go` | Tambah handler: `AdminImportUsers`, `AdminSendCredentials`, `ChangePassword`; tambah `must_change_password` ke `authResponse` |
| `internal/delivery/http/router.go` | `admin.POST("/users/import", ...)`, `admin.POST("/users/send-credentials", ...)`, `authed.PUT("/auth/change-password", ...)` |
| `internal/delivery/http/middleware/audit.go` | Tambah 3 audit entries |
| `pkg/email/sender.go` | Tambah `SendCredentials(to, fullName, password string) error` |

---

## Existing Code to Reuse

- `repo.CreateWithProfile` → `internal/repository/auth/repository.go` — dipakai per-user di loop import
- `repo.GetByEmail` → sama — cek duplikat sebelum insert
- `phone.NormalizeID` + `phone.ValidateE164` → `pkg/phone/phone.go`
- `bcrypt.GenerateFromPassword` (cost 12) → pattern dari `register.go`
- Fire-and-forget email goroutine → pattern dari `pkg/email/sender.go`
- `httperrors.Handle`, `apperrors.WithStack/Wrapf` → existing error pattern

---

## Password Generation

```go
const charset = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"
// 10 karakter random via crypto/rand — tidak disimpan plaintext
```

Password di-generate DUA KALI:
1. Saat import (D+1) — hanya untuk create akun, tidak dikirim ke user.
2. Saat send-credentials (D+2) — password baru di-generate lagi, di-hash, disimpan, lalu dikirim via email.

---

## Email Template (`SendCredentials`)

- Sambutan + nama lengkap
- Email login
- Password sementara
- Instruksi login + ganti password

---

## Error Cases

| Kondisi | HTTP | Code |
|---------|------|------|
| Tanpa JWT / bukan admin | 401/403 | `unauthorized` / `forbidden` |
| Email sudah terdaftar (per item) | — | Masuk ke `skipped_emails`, bukan error HTTP |
| Phone number invalid (per item) | — | Masuk ke `skipped_emails` |
| Current password salah (change-password) | 400 | `validation_error` |
| Field wajib kosong | 400 | `validation_error` |

---

## Acceptance Criteria

- [ ] `POST /admin/users/import` array 3 user (1 duplikat) → `created: 2, skipped: 1`
- [ ] `POST /admin/users/send-credentials` → email terkirim, `credentials_sent_at` terisi
- [ ] `POST /admin/users/send-credentials` lagi → `sent: 0` (semua sudah dapat email)
- [ ] Login dengan credentials email → response ada `must_change_password: true`
- [ ] `PUT /auth/change-password` sukses → login lagi → `must_change_password: false`
- [ ] `PUT /auth/change-password` dengan `current_password` salah → 400
- [ ] Tanpa JWT / bukan admin → 401/403

---

## Verification Steps

1. `make migrate-up` → kolom baru tersedia
2. `make sqlc` → generate kode dari invite.sql
3. `make build` → pastikan compile
4. Manual test sesuai acceptance criteria
5. `make swagger`
