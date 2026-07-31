# Feature: User Profile

## 1. Overview

A **Profile** extends a user's basic auth credentials with identity and community context: name, phone, photo, bio, and registration-form fields (gender, date of birth, occupation, city, referral source). Every user has exactly one profile, created automatically at registration.

Profiles serve multiple purposes: richer identity for community members, the phone number used for WhatsApp notifications, and completeness tracking (`is_completed`) so the frontend can prompt users to fill in missing required fields before joining a session.

The profile update UI is split into two separate pages:
- `/my/profile` — **Data Diri** (personal data)
- `/my/profile/address` — **Alamat Domisili** (home address, optional)

---

## 2. Data Model

### `user_profiles`

| Column | Type | Notes |
|--------|------|-------|
| `id` | BIGSERIAL | Primary key |
| `user_id` | BIGINT | FK → users.id (UNIQUE — one profile per user) |
| `full_name` | VARCHAR(100) | Display name |
| `phone_number` | VARCHAR(20) | E.164 format (e.g., `+6281234567890`) |
| `photo_url` | TEXT | External URL to profile photo |
| `bio` | TEXT | Short personal bio |
| `gender` | `gender_type` | `MALE` \| `FEMALE`; nullable |
| `date_of_birth` | DATE | Nullable; age must be ≥ 10 years |
| `occupation` | VARCHAR(100) | e.g., Student, Designer, Architect; nullable |
| `referral_source` | `referral_source_type` | `INSTAGRAM` \| `TIKTOK` \| `FRIEND` \| `LINKEDIN` \| `OTHER`; nullable |
| `province_id` | INT | nullable — referensi ke `provinsi.id` di master_data |
| `province_name` | VARCHAR(100) | nullable — auto-populated dari master_data saat save |
| `regency_id` | INT | nullable — referensi ke `kabupaten.id` di master_data; **bagian dari `is_completed`** |
| `regency_name` | VARCHAR(100) | nullable — auto-populated dari master_data saat save |
| `district_id` | INT | nullable — referensi ke `kecamatan.id` di master_data |
| `district_name` | VARCHAR(100) | nullable — auto-populated dari master_data saat save |
| `village_id` | INT | nullable — referensi ke `kelurahan.id` di master_data |
| `village_name` | VARCHAR(100) | nullable — auto-populated dari master_data saat save |
| `street_address` | TEXT | nullable — nomor rumah, RT/RW, nama jalan; maks 300 karakter |
| `created_at` | TIMESTAMPTZ | Auto-set |
| `updated_at` | TIMESTAMPTZ | Auto-updated |

The `user_profiles` table does not have soft delete — profiles are permanent. If a user is deleted, the profile is also deleted via FK cascade.

**Denormalisasi nama alamat**: nama (`province_name`, `regency_name`, `district_id`, `village_name`) disimpan bersama ID-nya di `user_profiles` agar `GET /profile` tidak perlu cross-DB join ke `master_data` setiap request. Backend mengisi nama dari `master_data` secara otomatis saat menyimpan — frontend hanya perlu mengirim ID.

### Enums

```sql
gender_type:          MALE, FEMALE
referral_source_type: INSTAGRAM, TIKTOK, FRIEND, LINKEDIN, OTHER
```

### Profile Completeness

`is_completed` adalah `true` ketika **semua** field berikut non-empty:
`full_name`, `phone_number`, `gender`, `date_of_birth`, `occupation`, `regency_id`.

Field `bio`, `photo_url`, `referral_source`, dan seluruh field alamat selain `regency_id` bersifat opsional dan tidak mempengaruhi `is_completed`.

---

## 3. Endpoints

### Get Own Profile
**`GET /api/v1/profile`** — Auth: Bearer (USER / ADMIN)

Returns the authenticated user's profile merged with basic user fields (email, role).

```json
// Response 200
{
  "message": "ok",
  "data": {
    "user_id": 1,
    "email": "user@example.com",
    "role": "USER",
    "full_name": "Faiz Fatah",
    "phone_number": "+6281234567890",
    "photo_url": "https://example.com/avatar.jpg",
    "bio": "Anggota komunitas sejak 2024",
    "gender": "MALE",
    "date_of_birth": "1995-08-17",
    "occupation": "Desainer",
    "referral_source": "INSTAGRAM",
    "province_id": 11,
    "province_name": "DKI JAKARTA",
    "regency_id": 153,
    "regency_name": "KOTA JAKARTA SELATAN",
    "district_id": 2100,
    "district_name": "TEBET",
    "village_id": 30100,
    "village_name": "TEBET BARAT",
    "street_address": "Jl. Tebet Raya No. 12 RT 01/RW 05",
    "is_completed": true,
    "created_at": "2026-05-16T10:00:00Z",
    "updated_at": "2026-05-16T10:00:00Z"
  }
}
```

Semua field alamat bisa `null` jika belum diisi.

### Update Own Profile
**`PUT /api/v1/profile`** — Auth: Bearer (USER / ADMIN)

Endpoint tunggal untuk update data diri maupun alamat. Semua field opsional — hanya field yang dikirim yang diupdate (partial update via COALESCE).

```json
// Request — contoh update data diri
{
  "full_name": "Faiz Fatah",
  "phone_number": "+6281234567890",
  "photo_url": "https://example.com/avatar.jpg",
  "bio": "Anggota komunitas sejak 2024",
  "gender": "MALE",
  "date_of_birth": "1995-08-17",
  "occupation": "Desainer",
  "referral_source": "INSTAGRAM"
}

// Request — contoh update alamat
{
  "province_id": 11,
  "regency_id": 153,
  "district_id": 2100,
  "village_id": 30100,
  "street_address": "Jl. Tebet Raya No. 12 RT 01/RW 05"
}

// Response 200
{
  "message": "profile updated",
  "data": { ... updated profile ... }
}
```

**Proses penyimpanan alamat di backend:**
1. Validasi setiap ID yang dikirim exist di tabel master_data yang sesuai
2. Validasi hierarki: `district_id` hanya valid jika `regency_id` ada (di request atau sudah tersimpan); `village_id` hanya valid jika `district_id` ada
3. Auto-fill nama (`province_name`, `regency_name`, `district_name`, `village_name`) dari master_data
4. Simpan ID + nama ke `user_profiles`

### Get Any User's Profile (Admin)
**`GET /api/v1/admin/users/:id`** — Auth: Bearer (ADMIN)

Returns user + profile for the given user ID. Includes all profile and address fields, plus `is_completed`.

### List All Users (Admin)
**`GET /api/v1/admin/users`** — Auth: Bearer (ADMIN)

Returns paginated list of users with their profiles.

Query params: `page`, `limit`, `role` (filter by USER/ADMIN), `search` (email or full_name ILIKE)

---

## 4. Validation Rules

### Data Diri

| Field | Rule |
|-------|------|
| `full_name` | 1–100 chars |
| `phone_number` | E.164 format jika dikirim: `^\+[1-9]\d{7,14}$` |
| `photo_url` | Valid URL jika dikirim |
| `bio` | Maks 500 chars |
| `gender` | Harus `MALE` atau `FEMALE` |
| `date_of_birth` | Format `YYYY-MM-DD`; umur ≥ 10 tahun |
| `occupation` | Maks 100 chars |
| `referral_source` | Harus salah satu: `INSTAGRAM`, `TIKTOK`, `FRIEND`, `LINKEDIN`, `OTHER` |

### Alamat Domisili

| Field | Rule |
|-------|------|
| `province_id` | Harus exist di tabel `provinsi` master_data jika dikirim |
| `regency_id` | Harus exist di tabel `kabupaten` master_data jika dikirim |
| `district_id` | Harus exist di tabel `kecamatan` master_data; `regency_id` harus ada (di request atau sudah tersimpan) |
| `village_id` | Harus exist di tabel `kelurahan` master_data; `district_id` harus ada (di request atau sudah tersimpan) |
| `street_address` | Maks 300 chars |

---

## 5. Error Cases

| Status | Error | Trigger |
|--------|-------|---------|
| 400 | `validation_error` | Format tidak valid, panjang melebihi batas, nilai enum tidak dikenal, hierarki alamat tidak konsisten |
| 400 | `validation_error` | `district_id` dikirim tapi `regency_id` tidak ada |
| 400 | `validation_error` | `village_id` dikirim tapi `district_id` tidak ada |
| 404 | `not_found` | `province_id`, `regency_id`, `district_id`, atau `village_id` tidak ditemukan di master_data |
| 401 | `unauthorized` | Tidak ada Bearer token |
| 403 | `forbidden` | Non-admin mengakses profil user lain |
| 404 | `not_found` | Admin request user yang tidak exist |

---

## 6. UI/UX — Page Split

### `/my/profile` — Data Diri

Form fields: `full_name`, `phone_number`, `gender`, `date_of_birth`, `occupation`, `bio`, `photo`, `referral_source`

- Tampilkan indikator kelengkapan profil (`is_completed`) beserta daftar field mana yang masih kosong
- Link/button navigasi ke `/my/profile/address`
- Email ditampilkan tapi read-only (tidak bisa diubah)

### `/my/profile/address` — Alamat Domisili

Cascading combobox:

1. **Provinsi** — load semua 38 provinsi dari `GET /master-data/provinces` (eager, saat halaman dibuka)
2. **Kota / Kabupaten*** — lazy load via `GET /master-data/regencies?province_id=:id` setelah provinsi dipilih; di-disabled sampai provinsi dipilih; label diberi tanda wajib untuk is_completed
3. **Kecamatan** — lazy load via `GET /master-data/districts?regency_id=:id` setelah kota dipilih; opsional
4. **Kelurahan** — lazy load via `GET /master-data/villages?district_id=:id` setelah kecamatan dipilih; opsional
5. **Alamat Lengkap** — textarea (nomor rumah, RT/RW, nama jalan); opsional; maks 300 karakter

**UX Rules:**
- Regency disabled sampai province dipilih
- District disabled sampai regency dipilih
- Village disabled sampai district dipilih
- Jika province di-reset, otomatis clear regency, district, village, dan street_address
- Jika semua field alamat null (user belum pernah mengisi), halaman tampil dalam state kosong — bukan error
- Submit hanya mengirim field yang berubah (tidak perlu kirim semua field sekaligus)

---

## 7. Acceptance Criteria

- [ ] Profile dibuat otomatis saat user registrasi
- [ ] User terautentikasi bisa get profil sendiri
- [ ] Partial update: mengirim hanya `phone_number` hanya mengupdate field itu
- [ ] Phone number E.164 tidak valid → 400
- [ ] `date_of_birth` dengan umur < 10 tahun → 400
- [ ] Nilai `gender` atau `referral_source` tidak valid → 400
- [ ] `is_completed` = true hanya jika 6 field (full_name, phone, gender, DOB, occupation, regency_id) semua non-empty
- [ ] Admin bisa get profil user mana pun via `/admin/users/:id`
- [ ] User tidak bisa GET profil user lain → 403
- [ ] `province_id` yang tidak exist di master_data → 404
- [ ] `district_id` dikirim tanpa `regency_id` → 400
- [ ] `village_id` dikirim tanpa `district_id` → 400
- [ ] Nama alamat (`province_name`, `regency_name`, dst.) auto-populated dari master_data saat save — frontend tidak perlu mengirim nama
- [ ] GET /profile mengembalikan semua field alamat; null jika belum diisi
- [ ] Halaman `/my/profile/address` menampilkan state kosong (bukan error) jika alamat belum pernah diisi
- [ ] Cascading: regency disabled sampai province dipilih; district disabled sampai regency dipilih; dst.
- [ ] Reset province otomatis clear semua field turunannya
