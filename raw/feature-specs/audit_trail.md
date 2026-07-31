# Audit Trail

## Tujuan

Mencatat semua aktivitas mutasi yang dilakukan oleh admin dan user ke dalam tabel `audit_logs` di database, sehingga dapat di-query untuk keperluan investigasi, compliance, dan monitoring.

## Skema Tabel

```sql
CREATE TABLE audit_logs (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_id      BIGINT NULL REFERENCES users(id) ON DELETE SET NULL,
    action        VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50)  NOT NULL,
    resource_id   VARCHAR(100) NULL,
    status        VARCHAR(20)  NOT NULL DEFAULT 'success',
    error_message TEXT NULL,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

- `actor_id` → FK ke `users.id`; NULL jika aksi tanpa autentikasi
- `resource_id` → ID entitas yang dikenai aksi; NULL untuk operasi create (ID belum diketahui di level middleware)
- `status` → `success` atau `failed`
- Email dan role aktor tidak disimpan — bisa di-JOIN dari tabel `users` dan `user_profiles`

## Cara Kerja

Middleware `AuditLogger` didaftarkan secara global di router (setelah `RequestLogger`). Setelah setiap handler selesai (`c.Next()`), middleware memeriksa apakah route tersebut ada di peta `auditRouteMap`. Jika ada, log ditulis secara **async** (goroutine fire-and-forget) — tidak memblokir HTTP response.

## Aktivitas yang Diaudit

### User Actions

| Action | Resource Type | Endpoint |
|--------|--------------|----------|
| `profile.update` | `profile` | PUT /profile |
| `ticket.book` | `ticket` | POST /tickets |
| `ticket.cancel` | `ticket` | DELETE /tickets/:id |
| `image.delete` | `image` | DELETE /images/:id |

### Admin Actions

| Action | Resource Type | Endpoint |
|--------|--------------|----------|
| `class.create` | `class` | POST /admin/classes |
| `class.update` | `class` | PUT /admin/classes/:id |
| `class.delete` | `class` | DELETE /admin/classes/:id |
| `session.create` | `session` | POST /admin/classes/:id/sessions |
| `session.update` | `session` | PUT /admin/classes/:id/sessions/:session_id |
| `session.delete` | `session` | DELETE /admin/classes/:id/sessions/:session_id |
| `ticket.admin_cancel` | `ticket` | PUT /admin/tickets/:id/cancel |
| `attendance.scan_qr` | `attendance` | POST /admin/attendance/scan |
| `attendance.manual_record` | `attendance` | POST /admin/tickets/:id/attend |

## Endpoint Admin

```
GET /api/v1/admin/audit-logs
Authorization: Bearer <admin_token>
```

### Query Parameters

| Parameter | Type | Deskripsi |
|-----------|------|-----------|
| `actor_id` | int | Filter berdasarkan ID user |
| `action` | string | Filter berdasarkan action (e.g. `ticket.book`) |
| `resource_type` | string | Filter berdasarkan tipe entitas |
| `status` | string | `success` atau `failed` |
| `start_date` | string (RFC3339) | Filter dari tanggal ini |
| `end_date` | string (RFC3339) | Filter sampai tanggal ini |
| `page` | int | Nomor halaman (default 1) |
| `page_size` | int | Item per halaman (default 20) |

### Contoh Response

```json
{
  "message": "OK",
  "data": {
    "items": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "actor_id": 42,
        "action": "ticket.book",
        "resource_type": "ticket",
        "resource_id": null,
        "status": "success",
        "created_at": "2026-05-18T12:00:00Z"
      }
    ],
    "total": 1,
    "page": 1,
    "page_size": 20
  }
}
```

## Catatan Implementasi

- Gagal menulis audit log **tidak** memblokir atau menggagalkan HTTP response
- Auth endpoints (login, register) tidak diaudit karena tidak memiliki JWT context untuk mengidentifikasi aktor
- `resource_id` untuk operasi create bernilai NULL karena ID baru tidak tersedia di level middleware
