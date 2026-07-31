# Payment Feature

## Overview

Harga tiket masuk bersifat mandatory untuk session berbayar (`sessions.price_min > 0`). Saat user mendaftar ke session berbayar, sistem otomatis membuat record `payments` dengan status `PENDING`. User upload bukti transfer — untuk pembayaran TICKET type, sistem **auto-confirm** tanpa review admin.

Session dengan `price_min = 0` (gratis) → tiket langsung aktif tanpa payment.

Provider saat ini: **MANUAL** (QRIS). Syarat & ketentuan pembayaran diambil dari `classes.payment_tnc` dan ditampilkan frontend sebelum user melanjutkan ke pembayaran. Kolom `provider`, `external_id`, dan `payment_url` tersedia untuk integrasi Xendit ke depannya.

---

## Data Model

```sql
ALTER TABLE sessions ADD COLUMN price_min BIGINT NOT NULL DEFAULT 0;  -- 0 = gratis

CREATE TYPE payment_status AS ENUM ('PENDING', 'CONFIRMED', 'REJECTED', 'EXPIRED');
-- EXPIRED: payment dibatalkan otomatis karena seat lock habis waktu (lihat seat-lock.md)
CREATE TYPE payment_type   AS ENUM ('TICKET', 'DONATION', 'INFAQ');

CREATE TABLE payments (
    id             BIGSERIAL PRIMARY KEY,
    user_id        BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    session_id     BIGINT REFERENCES sessions(id) ON DELETE SET NULL,
    amount         BIGINT NOT NULL CHECK (amount > 0 AND amount <= 100000000),
    type           payment_type NOT NULL DEFAULT 'TICKET',
    provider       VARCHAR(50) NOT NULL DEFAULT 'MANUAL',   -- MANUAL | XENDIT
    external_id    VARCHAR(255) NULL,                        -- Xendit invoice ID
    payment_url    TEXT NULL,                                -- Xendit payment link
    transfer_ref   VARCHAR(100) NULL,                        -- user-reported QRIS ref
    proof_image_id BIGINT REFERENCES images(id) ON DELETE SET NULL,
    status         payment_status NOT NULL DEFAULT 'PENDING',
    admin_note     TEXT,
    confirmed_at   TIMESTAMPTZ,
    rejected_at    TIMESTAMPTZ,
    reviewed_by    BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ...
);

ALTER TABLE tickets ADD COLUMN payment_id BIGINT REFERENCES payments(id) ON DELETE SET NULL;
-- NULL = gratis session
```

---

## Flows

### Session Gratis (`price_min = 0`)
1. User `POST /tickets` → tiket CONFIRMED langsung.
2. Tidak ada payment row dibuat.

### Session Berbayar (`price_min > 0`) — MANUAL (QRIS)
1. User `POST /tickets` → sistem buat `payments` PENDING + tiket **WAITING_PAYMENT** dengan `payment_id` dan `expires_at` set.
2. Response ticket berisi `session_price_min`, `payment_status = "PENDING"`, `expires_at`.
3. User transfer via QRIS lalu `PATCH /payments/:id/proof` dengan `transfer_ref` dan/atau `proof_image_id`.
4. **Auto-confirm:** payment + tiket langsung CONFIRMED tanpa review admin.
5. Tiket valid untuk absensi.

Jika user tidak upload bukti sebelum `expires_at`: cron otomatis cancel tiket dan set payment ke `EXPIRED`. Lihat [seat-lock.md](seat-lock.md).

### Session Berbayar — XENDIT (planned)
1. User `POST /tickets` → sistem buat Xendit invoice → `payments` PENDING dengan `external_id` dan `payment_url`.
2. User redirect ke `payment_url` untuk bayar.
3. Xendit webhook → payment CONFIRMED otomatis.

---

## Endpoints

### PATCH /api/v1/payments/:id/proof
**Auth:** Bearer JWT (user — owner payment)

Request:
```json
{
  "transfer_ref": "REF123456",
  "proof_image_id": 42
}
```

Response 200: payment object dengan status PENDING.

---

### GET /api/v1/admin/payments
**Auth:** Bearer JWT + Admin role

Query params:
| Param | Type | Default | Keterangan |
|-------|------|---------|------------|
| `page` | int | 1 | Halaman |
| `limit` | int | 20 | Items per halaman |
| `status` | string | - | Filter: PENDING, CONFIRMED, REJECTED |
| `session_id` | int | - | Filter by session |

---

### PATCH /api/v1/admin/payments/:id/confirm
**Auth:** Bearer JWT + Admin role

Response 200: payment object dengan status CONFIRMED.

---

### PATCH /api/v1/admin/payments/:id/reject
**Auth:** Bearer JWT + Admin role

Request:
```json
{ "note": "Bukti transfer tidak sesuai" }
```

Response 200: payment object dengan status REJECTED.

---

## Jenis Payment (`type`)

| Type | Dibuat oleh | Terikat session? | Keterangan |
|------|-------------|-----------------|------------|
| `TICKET` | Sistem (saat register) | Ya | Pembayaran tiket masuk wajib |
| `DONATION` | User (sukarela) | Opsional | Donasi bebas nominal |
| `INFAQ` | User (sukarela) | Opsional | Infaq bebas nominal |

TICKET tidak bisa dibuat manual oleh user via `POST /payments` — dibuat otomatis saat registrasi session berbayar.

---

## Endpoints Tambahan

### POST /api/v1/payments
**Auth:** Bearer JWT (user) — khusus DONATION dan INFAQ

Request:
```json
{
  "type": "DONATION",
  "amount": 50000,
  "session_id": 7
}
```

Response 201: payment object dengan status PENDING.

---

## Business Rules

- `session.price_min = 0` → tiket gratis, tidak ada payment row.
- `session.price_min > 0` → payment TICKET PENDING dibuat otomatis saat register; `amount` = `price_min` sebagai placeholder.
- User update nominal aktual via `PATCH /payments/:id/proof`; divalidasi `amount >= session.price_min`.
- DONATION dan INFAQ dibuat manual user via `POST /payments`; nominal bebas, harus > 0.
- User hanya bisa submit proof untuk payment miliknya sendiri yang PENDING.
- Untuk TICKET type: payment auto-confirm saat user submit proof — tidak perlu review admin.
- Untuk DONATION/INFAQ: payment tetap PENDING setelah submit proof; admin review via `PATCH /admin/payments/:id/confirm` atau `reject`.
- Payment `EXPIRED` tidak bisa di-confirm atau di-reject.
- Admin list dapat difilter by `type` (`?type=TICKET`, `?type=DONATION`, `?type=INFAQ`).
- `transfer_ref` opsional, maks 100 karakter.
- Provider `MANUAL` = QRIS + admin review. Provider `XENDIT` = otomatis via webhook (planned).

---

## Error Cases

| Kondisi | HTTP | Code |
|---------|------|------|
| Tidak ada JWT | 401 | `unauthorized` |
| Payment tidak ditemukan / bukan milik user | 404 | `not_found` |
| Payment sudah CONFIRMED/REJECTED (submit proof) | 400 | `bad_request` |
| Payment tidak PENDING (confirm/reject) | 400 | `bad_request` |
| Payment sudah EXPIRED (confirm/reject) | 400 | `bad_request` |
| Admin endpoint diakses non-admin | 403 | `forbidden` |
