# Admin: Filter Status di Menu Admin Pembayaran

## Latar Belakang

Halaman Admin Pembayaran (`/admin/[seriesId]/payments`) sudah punya filter status, tapi hanya 3 opsi: **All / PENDING / CONFIRMED** — dengan label mentah bahasa Inggris. Admin tidak bisa memfilter payment yang sudah **kadaluwarsa** (lewat batas waktu 30 menit tanpa upload bukti transfer), padahal status ini sudah tersimpan di DB (`payment_status.EXPIRED`, lihat [seat-lock.md](seat-lock.md)).

Fitur ini menambahkan opsi filter **Kadaluwarsa** dan mengganti label filter existing ke bahasa Indonesia yang konsisten dengan istilah yang sudah dipakai di [admin-payment-status-session-detail.md](admin-payment-status-session-detail.md).

---

## Business Rules

| Filter (label UI) | Query param | Payment status |
|---|---|---|
| All | *(tidak ada)* | Semua status (termasuk `REJECTED`) |
| Belum Bayar | `status=PENDING` | `PENDING` |
| Lunas | `status=CONFIRMED` | `CONFIRMED` |
| Kadaluwarsa | `status=EXPIRED` | `EXPIRED` |

- `EXPIRED` di-set otomatis oleh cron `ticket_expire` saat tiket `WAITING_PAYMENT` melewati `expires_at` (default 30 menit, config `seat_lock.duration_minutes` — lihat [seat-lock.md](seat-lock.md)). Tidak ada aksi manual admin untuk masuk ke status ini.
- `REJECTED` **sengaja tidak** dijadikan opsi filter terpisah — di luar scope 4 opsi yang diminta (All/Belum Bayar/Lunas/Kadaluwarsa). Payment `REJECTED` tetap muncul di filter "All".
- Filter bersifat mutually exclusive (pilih salah satu), default `All` saat halaman pertama dibuka.

---

## Perubahan Backend

Tidak ada perubahan wajib. Endpoint `GET /api/v1/admin/payments` sudah menerima `status` sebagai query param bebas (tanpa whitelist) dan meneruskannya langsung ke repository — `?status=EXPIRED` sudah berfungsi apa adanya karena `EXPIRED` sudah menjadi bagian dari enum `payment_status` di DB.

Rapikan (nice-to-have, konsistensi kode):
- Tambahkan konstanta `StatusExpired = "EXPIRED"` di `internal/domain/payment/entity.go`, sejajar dengan `StatusPending`, `StatusConfirmed`, `StatusRejected` yang sudah ada (saat ini `EXPIRED` hanya ada di generated sqlc model, tidak di domain const).
- Update swagger comment `@Param status query string false "Filter by status (...)"` di `internal/delivery/http/payment/handler.go` (dekat `AdminList`) supaya menyebut `EXPIRED` juga.

---

## Perubahan Frontend

**File:** `src/app/(admin)/admin/[seriesId]/payments/page.tsx`

### Tambah opsi filter + label Indonesia

```ts
const FILTERS = ["all", "PENDING", "CONFIRMED", "EXPIRED"] as const;

const FILTER_LABELS: Record<(typeof FILTERS)[number], string> = {
  all: "Semua",
  PENDING: "Belum Bayar",
  CONFIRMED: "Lunas",
  EXPIRED: "Kadaluwarsa",
};
```

### Update validasi `status` dari `searchParams`

```ts
const status =
  rawStatus === "PENDING" || rawStatus === "CONFIRMED" || rawStatus === "EXPIRED"
    ? rawStatus
    : "all";
```

### Render label dari `FILTER_LABELS` alih-alih uppercase string status mentah.

**File:** `src/lib/payment.ts`

Tambah helper `isPaymentExpired`, mengikuti pola `isPaymentConfirmed` / `isPaymentPending` yang sudah ada:

```ts
export const isPaymentExpired = (
  status: string | null | undefined,
): boolean => (status ?? "").trim().toUpperCase() === "EXPIRED";
```

Dipakai untuk menentukan variant Badge (misal warna merah/muted) pada baris payment `EXPIRED` di tabel.

**File:** `src/lib/tj-api/payments.ts` — tidak berubah, `status` sudah passthrough string bebas ke API.

---

## Files yang Diubah

| Repo | File |
|---|---|
| `tj-api` | `internal/domain/payment/entity.go` (tambah const, opsional) |
| `tj-api` | `internal/delivery/http/payment/handler.go` (update swagger comment, opsional) |
| `terangjakarta-web-frontend` | `src/app/(admin)/admin/[seriesId]/payments/page.tsx` |
| `terangjakarta-web-frontend` | `src/lib/payment.ts` |

---

## Verification

1. `GET /admin/payments?status=EXPIRED` → response hanya berisi payment dengan status `EXPIRED`.
2. Buka `/admin/:seriesId/payments`, klik filter **Kadaluwarsa** → hanya payment yang sudah lewat batas 30 menit tanpa proof yang tampil.
3. Filter **Belum Bayar** dan **Lunas** tetap berfungsi seperti sebelumnya (tidak regresi).
4. Filter **All** (default) tetap menampilkan semua status termasuk `EXPIRED` dan `REJECTED`.
5. Label tombol filter tampil dalam bahasa Indonesia: Semua / Belum Bayar / Lunas / Kadaluwarsa.
