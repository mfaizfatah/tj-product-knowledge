# Admin: Payment Status di Halaman Detail Session

## Latar Belakang

Tiket yang berstatus `WAITING_PAYMENT` menempati slot (lock seat), tetapi saat ini tidak terlihat di halaman detail session. Admin hanya melihat peserta dengan status `CONFIRMED`, sehingga tidak bisa mengetahui siapa yang belum menyelesaikan pembayaran.

Fitur ini menampilkan semua tiket aktif (termasuk `WAITING_PAYMENT`) di tab Registered, lengkap dengan indikator payment status per peserta.

---

## Business Rules

- Tiket `WAITING_PAYMENT` tetap menghitung sebagai "registered" di backend (lock seat). UI harus konsisten dengan ini.
- Tiket `CANCELLED` tetap disembunyikan.
- Badge payment ditampilkan **hanya jika sesi berbayar** (tiket punya `payment_id`):
  - `CONFIRMED` + punya `payment_id` → badge **Lunas** (hijau)
  - `WAITING_PAYMENT` → badge **Belum Bayar** (amber) + tampilkan batas waktu (`expires_at`)
  - `CONFIRMED` tanpa `payment_id` → tidak ada badge (sesi gratis)

---

## Perubahan Backend

### Endpoint

`GET /admin/sessions/:session_id/tickets`

### SQL Query — `ListTicketsWithUserBySessionID`

Tambahkan LEFT JOIN ke tabel `payments`:

```sql
LEFT JOIN payments py ON py.id = t.payment_id AND py.session_id = t.session_id
```

Tambahkan field ke SELECT:

```sql
py.status    AS payment_status,
t.expires_at AS expires_at
```

### Response — `adminTicketResponse`

Tambahkan field:

```go
PaymentStatus *string `json:"payment_status,omitempty"`
ExpiresAt     *string `json:"expires_at,omitempty"`
```

### Domain Entity — `TicketWithUser`

```go
PaymentStatus *string
ExpiresAt     *time.Time
```

---

## Perubahan Frontend

**File:** `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx`

### Filter Tiket

```ts
// active (Offline - Registered tab)
const active = offlineTickets.filter(
  (t) => (t.status === "CONFIRMED" || t.status === "WAITING_PAYMENT") && !isAttended(t),
);

// onlineTickets (Online tab)
const onlineTickets = tickets.filter(
  (t) => t.attendance_type === "ONLINE" &&
    (t.status === "CONFIRMED" || t.status === "WAITING_PAYMENT"),
);
```

### Badge Component

```tsx
const PaymentBadge = ({ ticket }: { ticket: TjTicket }) => {
  if (ticket.status === "WAITING_PAYMENT") {
    return (
      <span className="inline-flex items-center rounded-full bg-amber-100 px-2 py-0.5 text-[11px] font-medium text-amber-800">
        Belum Bayar
      </span>
    );
  }
  if (ticket.payment_id) {
    return (
      <span className="inline-flex items-center rounded-full bg-green-100 px-2 py-0.5 text-[11px] font-medium text-green-800">
        Lunas
      </span>
    );
  }
  return null;
};
```

Badge diletakkan di bawah nama user (bukan kolom terpisah), sehingga tabel tetap 2 kolom. Untuk `WAITING_PAYMENT`, tampilkan juga baris `expires_at`:

```tsx
<TableCell>
  <p className="text-sm font-medium">{t.user_name}</p>
  <p className="text-xs text-muted-foreground">{t.user_email}</p>
  <div className="mt-1 flex flex-wrap items-center gap-1.5">
    <PaymentBadge ticket={t} />
    {t.status === "WAITING_PAYMENT" && t.expires_at && (
      <span className="text-[11px] text-muted-foreground">
        Batas: {formatInAppTz(t.expires_at, "d MMM HH:mm")}
      </span>
    )}
  </div>
</TableCell>
```

---

## Files yang Diubah

| Repo | File |
|---|---|
| `tj-api` | `internal/db/queries/tickets.sql` |
| `tj-api` | `internal/db/sqlc/` (auto-generated via `make sqlc`) |
| `tj-api` | `internal/domain/ticket/entity.go` |
| `tj-api` | `internal/repository/ticket/mapper.go` |
| `tj-api` | `internal/delivery/http/ticket/handler.go` |
| `terangjakarta-web-frontend` | `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx` |

---

## Verification

1. `make sqlc && make build` — pastikan compile tanpa error
2. `GET /admin/sessions/:id/tickets` — response harus include `payment_status` dan `expires_at`
3. Halaman detail session dengan tiket `WAITING_PAYMENT` → tampil di Registered + badge "Belum Bayar" + batas waktu
4. Tiket `CONFIRMED` berbayar → badge "Lunas"
5. Tiket `CONFIRMED` sesi gratis → tidak ada badge
6. Count "Registered (N)" ikut menghitung `WAITING_PAYMENT`
