# Feature: Label Lokasi + Link Google Maps di Session

## Latar Belakang

Kolom `sessions.location` saat ini adalah satu field teks bebas (`VARCHAR(255)`). Konvensinya diisi nama tempat ("Gedung A, Lantai 3, Jakarta" — lihat [session.md](session.md)), tapi tidak ada validasi yang mencegah admin mengisi field ini dengan link Google Maps mentah. Karena hanya satu field, di praktiknya sering hanya link Maps yang diisi — sehingga di semua tempat lokasi ditampilkan (halaman detail session publik, tiket, waitlist confirm, notifikasi email/WA), yang muncul adalah URL mentah, bukan nama tempat yang mudah dibaca. Field ini juga **tidak pernah dibuat clickable** — di semua halaman `location` cuma dirender sebagai teks biasa (`MetaRow`/`PassportFact`/`DetailRow`), bukan link.

Fitur ini memisahkan lokasi menjadi dua bagian — **label nama tempat** dan **link Google Maps** — supaya:
1. Admin selalu punya tempat mengisi nama lokasi yang enak dibaca ("Kedai Kopi Senja, Kemang").
2. Link Maps (opsional) bisa disertakan terpisah dan tampil sebagai tautan "Buka di Maps", bukan URL mentah di tengah teks.
3. Kombinasi label + link ini tampil konsisten di **semua tempat** lokasi saat ini muncul.

---

## Business Rules

| Field | Type | Wajib? | Catatan |
|---|---|---|---|
| `location_name` | VARCHAR(255) | Wajib untuk OFFLINE, opsional untuk ONLINE | Nama/label tempat, human-readable. Menggantikan `location` lama (data existing di-backfill ke sini, lihat Migration). |
| `location_url` | TEXT | Opsional | Link Google Maps (`https://maps.app.goo.gl/...` atau `https://goo.gl/maps/...`). Tidak divalidasi format spesifik selain URL valid. |

- Jika `location_url` kosong → tampilkan `location_name` sebagai teks biasa (perilaku sama seperti sekarang).
- Jika `location_url` terisi → `location_name` dirender sebagai **link** yang membuka `location_url` di tab baru (ikon "📍"/"open in new" mengikuti pola existing).
- Berlaku sama seperti aturan `location` lama: relevan untuk OFFLINE (dan HYBRID offline-capable), opsional/biasanya kosong untuk ONLINE murni (lihat [hybrid_session.md](hybrid_session.md)).
- `directions_image_url` (gambar petunjuk arah) tetap terpisah, tidak berubah.

---

## Data Model

Migration baru di atas tabel `sessions` (lihat skema awal di [session.md](session.md) §3):

```sql
ALTER TABLE sessions RENAME COLUMN location TO location_name;
ALTER TABLE sessions ADD COLUMN location_url TEXT NULL;
```

Tidak perlu backfill tambahan — data lama di `location` otomatis jadi `location_name` lewat rename. Admin bisa isi `location_url` belakangan lewat edit session untuk data lama.

---

## Perubahan Backend

Field `Location *string` saat ini ada di beberapa domain/DTO yang semuanya menyalin dari `sessions.location` lewat JOIN. Pola perubahannya sama di semua tempat: rename `Location` → `LocationName`, tambah `LocationURL *string`.

Representative locations (pattern berulang, terapkan sama di semua yang serupa):
- **Domain entity:** `internal/domain/session/entity.go` (field `Location *string` di 3 tempat — create/update input, entity), `internal/domain/ticket/entity.go:42`, `internal/domain/waitinglist/entity.go:33` (`SessionLocation`)
- **sqlc model & queries:** `internal/db/models.go`, `internal/db/sessions.sql.go`, `internal/db/tickets.sql.go` (alias `SessionLocation`) — regenerate via `make sqlc` setelah update `internal/db/queries/*.sql`
- **Repository mapper:** `internal/repository/session/mapper.go`, `internal/repository/ticket/mapper.go`
- **HTTP DTO (request & response):** `internal/delivery/http/session/handler.go`, `internal/delivery/http/ticket/handler.go`
- **Notifikasi (email/WA) — sudah setengah siap:** `pkg/whatsapp/sender.go` dan `pkg/email/sender.go` **sudah punya parameter `mapsURL` terpisah** di `TicketRegistered`/`registeredCaption`/`BuildTicketEmail`, lengkap dengan rendering-nya (WA: `"🔗 Google Maps Lokasi Acara: %s"`; email: `<a href="%s">Google Maps Lokasi Acara</a>`). Yang belum ada cuma sumber datanya — di `internal/usecase/ticket/notify.go:92,95`, `mapsURL` saat ini **selalu dikirim `""`** karena belum ada field `location_url` di session. Setelah field ini ada, cukup ganti `""` → `*tw.LocationURL` (nil-safe) di kedua call site tsb; template WA/email tidak perlu diubah lagi.
- **Field rename:** baris yang baca `tw.Location` di `notify.go` ikut berubah jadi `tw.LocationName` mengikuti rename di domain ticket.

Validasi create/update session: `location_name` required untuk OFFLINE (mengikuti aturan lama untuk `location`), `location_url` selalu opsional, harus URL valid jika diisi.

---

## Perubahan Frontend

**Tipe data** — split `location: string` jadi `location_name: string` + `location_url?: string | null` di semua type yang punya field ini:
- `src/lib/tj-api/sessions.ts` (`TjSession`, create/update payload)
- `src/lib/tj-api/tickets.ts` (`TjTicket`)
- `src/lib/tj-api/waitlist.ts` (`TjWaitlistEntry`, `TjWaitlistConfirmEntry`)

**Komponen render bersama** — buat satu helper/komponen `LocationDisplay({ name, url })` supaya semua halaman pakai render yang sama (label teks, atau label + link "Buka di Maps" jika `url` ada), lalu pakai di setiap tempat yang sebelumnya render `location` sebagai teks polos:
- `src/app/(public)/s/[classId]/session/[sessionId]/session-client.tsx` (`MetaRow`)
- `src/app/(public)/s/[classId]/session/[sessionId]/register-dialog.tsx`
- `src/app/(public)/page.tsx` (listing, termasuk fallback "Lokasi diumumkan menyusul")
- `src/app/(public)/waitlist/[id]/confirm/confirm-client.tsx` (`DetailRow`)
- `src/app/(member)/my/tickets/[ticketId]/page.tsx` (`PassportFact`) dan `confirm/confirm-attendance.tsx`
- `src/app/(admin)/admin/scan/page.tsx`
- `src/lib/notifications/templates.ts` — belum live (stub v1.1, belum dipanggil dari `index.ts`); tetap update tipe `location: string | null` → `location_name`/`location_url` supaya konsisten saat template ini diaktifkan nanti. Notifikasi yang benar-benar terkirim ke user hari ini lewat backend (`pkg/whatsapp/sender.go`, `pkg/email/sender.go`), lihat bagian Perubahan Backend.

**Form admin** — pisah jadi 2 input:
- `src/app/(admin)/admin/[seriesId]/create-session-dialog.tsx` — input `location` (id) jadi 2 input: "Nama Lokasi" (`location_name`) dan "Link Google Maps" (`location_url`, optional)
- `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/edit-session-dialog.tsx` — sama, `defaultValue` dari `session.location_name` / `session.location_url`
- `src/app/(admin)/admin/[seriesId]/actions.ts` — update schema Zod (field `location` → `location_name` + `location_url`)

---

## Files yang Diubah (representative)

| Repo | Area | Contoh file |
|---|---|---|
| `tj-api` | Migration | `migrations/xxxxx_rename_session_location.up.sql` |
| `tj-api` | Domain/DTO/mapper (pola berulang) | `internal/domain/session/entity.go`, `internal/domain/ticket/entity.go`, `internal/domain/waitinglist/entity.go`, `internal/repository/session/mapper.go`, `internal/repository/ticket/mapper.go`, `internal/delivery/http/session/handler.go`, `internal/delivery/http/ticket/handler.go` |
| `tj-api` | Notifikasi | `internal/usecase/ticket/notify.go` |
| `terangjakarta-web-frontend` | Types | `src/lib/tj-api/sessions.ts`, `tickets.ts`, `waitlist.ts` |
| `terangjakarta-web-frontend` | Komponen render bersama | komponen baru `LocationDisplay` (lokasi disarankan: `src/components/`) |
| `terangjakarta-web-frontend` | Halaman yang menampilkan lokasi (pola berulang) | `session-client.tsx`, `register-dialog.tsx`, `(public)/page.tsx`, `confirm-client.tsx`, ticket `page.tsx` & `confirm-attendance.tsx`, admin `scan/page.tsx` |
| `terangjakarta-web-frontend` | Form admin | `create-session-dialog.tsx`, `edit-session-dialog.tsx`, `actions.ts` |
| `terangjakarta-web-frontend` | Notifikasi | `src/lib/notifications/templates.ts` |

---

## Verification

1. `make sqlc && make build` di backend — pastikan compile tanpa error setelah rename field.
2. Buat/edit session OFFLINE dengan `location_name` + `location_url` → response API mengembalikan kedua field.
3. Halaman detail session publik, tiket, dan waitlist confirm menampilkan nama lokasi sebagai link "Buka di Maps" saat `location_url` ada.
4. Session tanpa `location_url` tetap tampil sebagai teks biasa (tidak ada link kosong/rusak).
5. Email dan pesan WA konfirmasi tiket menampilkan `location_name` + link Maps terpisah (jika ada), fallback ke "Lokasi akan diumumkan" jika `location_name` kosong.
6. Data session lama (sebelum migration) tetap tampil benar — `location_name` terisi dari `location` lama, `location_url` kosong sampai admin update manual.
