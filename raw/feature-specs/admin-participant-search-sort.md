# Admin: Search & Sort Nama Peserta di Session Participant List

## Latar Belakang

Halaman detail sesi (`/admin/[seriesId]/sessions/[sessionId]`) menampilkan tabel peserta per tab (Offline →
Registered / Attended, Online → Registered) — lihat [admin-participant-phone.md](admin-participant-phone.md)
untuk konteks tabel yang sama. Saat ini urutan tabel selalu `created_at DESC` (peserta terbaru daftar di
atas) dan tidak ada cara untuk mencari satu nama tertentu. Untuk sesi dengan peserta ramai, admin harus
scroll manual satu-satu untuk menemukan atau mengecek satu peserta.

Fitur ini menambahkan:
- **Search** by nama peserta (`user_profiles.full_name`), case-insensitive substring match.
- **Sort** by nama (A-Z / Z-A) atau waktu daftar (terbaru / terlama — default, sama seperti perilaku
  sekarang).

Implementasi backend-side (bukan filter client-side) karena endpoint sudah mengembalikan seluruh ticket satu
sesi sekaligus (unlimited), dan search/sort di sini akan jadi presedan pertama untuk pola serupa di endpoint
list lain (payments, waitlist, dst).

---

## Business Rules

| Aspek | Aturan |
|---|---|
| Field yang di-search | `user_profiles.full_name` saja. Email eksplisit **di luar scope** — bisa ditambah nanti kalau dibutuhkan. |
| Match | Case-insensitive substring (`ILIKE '%search%'`), konsisten dengan pola `ListUsersWithProfile` di `internal/db/queries/user_profiles.sql`. |
| Query param search | `search` (string, optional). Kosong/absen = tidak ada filter. |
| Query param sort | `sort_by` ∈ `{name, created_at}`, `sort_dir` ∈ `{asc, desc}`. |
| Default sort | `sort_by=created_at`, `sort_dir=desc` — **sama seperti perilaku sekarang**, jadi request tanpa param baru tidak regresi. |
| Sort by name tie-break | Kalau `sort_by=name`, dua peserta dengan nama sama diurutkan sekunder by `created_at DESC` (stabil, tidak random). |
| Invalid `sort_by`/`sort_dir` | Fallback ke default secara silent (bukan HTTP 400) — demi UX admin, bukan endpoint publik yang perlu validasi ketat. |
| Scope search & sort | Berlaku di level query (semua ticket sesi, offline+online, semua status non-cancelled) — split tab Offline/Online dan Registered/Attended tetap logic client-side seperti sekarang, dijalankan di atas hasil yang sudah difilter+diurutkan. |
| Pagination | Tidak berubah — endpoint tetap terima `page`/`limit` (default unlimited untuk halaman ini karena frontend fetch semua sekaligus). |

---

## Perubahan Backend (`tj-api`)

### 1. SQL — `internal/db/queries/tickets.sql`

Update `ListTicketsWithUserBySessionID` dan `CountTicketsBySessionID`. Pola ILIKE mengikuti presedan di
`internal/db/queries/user_profiles.sql:83-90` (`ListUsersWithProfile`). Dynamic sort **belum ada presedan di
codebase ini** — sqlc tidak bisa parameterize `ORDER BY` langsung, jadi pakai pola `CASE WHEN sqlc.arg(...)
THEN col END`:

```sql
-- name: ListTicketsWithUserBySessionID :many
SELECT
    t.id, t.user_id, t.session_id, t.ticket_code, t.short_code,
    t.attendance_type, t.status, t.confirmed_at, t.cancelled_at,
    t.anonymous_question, t.created_at, t.created_by, t.updated_at,
    t.deleted_at, t.attendance_confirmed_at, t.expires_at, t.payment_id,
    pay.status AS payment_status,
    img.r2_key AS proof_r2_key,
    img.is_public AS proof_is_public,
    prof.full_name AS user_name,
    prof.phone_number AS user_phone,
    u.email AS user_email
FROM tickets t
INNER JOIN users u ON u.id = t.user_id
INNER JOIN user_profiles prof ON prof.user_id = t.user_id
LEFT JOIN payments pay ON pay.id = t.payment_id
LEFT JOIN images img ON img.id = pay.proof_image_id
WHERE t.session_id = sqlc.arg('session_id')
  AND t.deleted_at IS NULL
  AND (
    (sqlc.narg('status')::ticket_status IS NULL AND t.status != 'CANCELLED')
    OR t.status = sqlc.narg('status')
  )
  AND (
    sqlc.narg('search')::text IS NULL
    OR sqlc.narg('search') = ''
    OR prof.full_name ILIKE '%' || sqlc.narg('search') || '%'
  )
ORDER BY
  CASE WHEN sqlc.arg('sort_by') = 'name' AND sqlc.arg('sort_dir') = 'asc'
       THEN prof.full_name END ASC,
  CASE WHEN sqlc.arg('sort_by') = 'name' AND sqlc.arg('sort_dir') = 'desc'
       THEN prof.full_name END DESC,
  CASE WHEN sqlc.arg('sort_by') = 'created_at' AND sqlc.arg('sort_dir') = 'asc'
       THEN t.created_at END ASC,
  CASE WHEN NOT (sqlc.arg('sort_by') = 'name' AND sqlc.arg('sort_dir') IN ('asc','desc'))
            AND NOT (sqlc.arg('sort_by') = 'created_at' AND sqlc.arg('sort_dir') = 'asc')
       THEN t.created_at END DESC,
  t.created_at DESC -- tie-break stabil untuk sort_by=name
LIMIT NULLIF(sqlc.arg('limit')::bigint, 0) OFFSET sqlc.arg('offset');

-- name: CountTicketsBySessionID :one
SELECT COUNT(*)::bigint AS total
FROM tickets t
INNER JOIN user_profiles prof ON prof.user_id = t.user_id
WHERE t.session_id = sqlc.arg('session_id')
  AND t.deleted_at IS NULL
  AND (
    (sqlc.narg('status')::ticket_status IS NULL AND t.status != 'CANCELLED')
    OR t.status = sqlc.narg('status')
  )
  AND (
    sqlc.narg('search')::text IS NULL
    OR sqlc.narg('search') = ''
    OR prof.full_name ILIKE '%' || sqlc.narg('search') || '%'
  );
```

> Catatan: `CASE WHEN` di atas dipilih agar tidak perlu string-concat SQL manual (rawan SQL injection) dan
> tetap kompatibel dengan sqlc static query. Perlu dicoba `EXPLAIN ANALYZE` saat implementasi — kalau
> performanya kurang baik untuk sesi sangat ramai, alternatif adalah 4 query terpisah (dipilih di Go layer
> berdasar whitelist `sort_by`/`sort_dir`) yang masing-masing punya `ORDER BY` statis.

Setelah edit `.sql`, jalankan `make sqlc` untuk regenerate `internal/db/`.

### 2. Domain — `internal/domain/ticket/entity.go`

Tambah field ke `AdminListInput` (line ~114-119):

```go
type AdminListInput struct {
	SessionID int64
	Status    *string
	Search    string
	SortBy    string // "name" | "created_at"
	SortDir   string // "asc" | "desc"
	Page      int
	Limit     int
}
```

### 3. Repository — `internal/repository/ticket/repository.go` (`ListBySessionID`, line ~304-338)

Teruskan `Search`, `SortBy`, `SortDir` ke params sqlc `ListTicketsWithUserBySessionIDParams` dan
`CountTicketsBySessionIDParams`. Konversi `Search` string kosong → `pgtype.Text{}` invalid, mengikuti pola
`listSearchFilter()` di `internal/repository/user/mapper.go:125-130` (bisa reuse helper serupa di
`internal/repository/ticket/mapper.go`).

### 4. Handler — `internal/delivery/http/ticket/handler.go` (`AdminList`, line ~415-447)

```go
func (h *Handler) AdminList(c *gin.Context) {
	sessionID, ok := parseID(c, "session_id")
	if !ok {
		return
	}

	input := ticketdomain.AdminListInput{
		SessionID: sessionID,
		Page:      queryInt(c, "page", 1),
		Limit:     queryIntUnlimited(c, "limit"),
		Search:    c.Query("search"),
		SortBy:    querySortBy(c),
		SortDir:   querySortDir(c),
	}
	if s := c.Query("status"); s != "" {
		input.Status = &s
	}
	// ...unchanged from here
}

func querySortBy(c *gin.Context) string {
	if v := c.Query("sort_by"); v == "name" {
		return "name"
	}
	return "created_at" // default, juga fallback untuk value invalid
}

func querySortDir(c *gin.Context) string {
	if v := c.Query("sort_dir"); v == "asc" {
		return "asc"
	}
	return "desc" // default, juga fallback untuk value invalid
}
```

Update swagger doc comment di atas `AdminList`:

```go
// @Param        search   query string false "Search by participant name (case-insensitive substring)"
// @Param        sort_by  query string false "Sort field: name or created_at (default created_at)"
// @Param        sort_dir query string false "Sort direction: asc or desc (default desc)"
```

Jalankan `make swagger` setelah update annotation.

### 5. Usecase — `internal/usecase/ticket/admin_list.go`

Tidak ada logic tambahan — usecase saat ini hanya passthrough `AdminListInput` ke repository dan resolve
presigned proof URL. Pastikan field baru ikut diteruskan (biasanya otomatis kalau input struct di-passthrough
langsung).

---

## Perubahan Frontend (`terangjakarta-web-frontend`)

### 1. `src/lib/tj-api/tickets.ts` (`listSessionTicketsAdmin`, line ~165-172)

```ts
export const listSessionTicketsAdmin = async (
  session_id: number,
  opts?: {
    search?: string;
    sortBy?: "name" | "created_at";
    sortDir?: "asc" | "desc";
  },
): Promise<ApiResult<TjPaginated<TjTicket>>> => {
  const params = new URLSearchParams();
  if (opts?.search) params.set("search", opts.search);
  if (opts?.sortBy) params.set("sort_by", opts.sortBy);
  if (opts?.sortDir) params.set("sort_dir", opts.sortDir);
  const qs = params.toString();
  const res = await apiFetch<TjPaginated<TjTicketRaw>>(
    `/admin/sessions/${session_id}/tickets${qs ? `?${qs}` : ""}`,
  );
  return res.ok ? apiOk(normalizeTicketPage(res.data)) : res;
};
```

### 2. `page.tsx` — `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/page.tsx`

Baca `searchParams` (Next.js server component) dan teruskan ke `listSessionTicketsAdmin`:

```tsx
export default async function SessionAdminPage({
  params,
  searchParams,
}: {
  params: Promise<{ seriesId: string; sessionId: string }>;
  searchParams: Promise<{ search?: string; sort_by?: string; sort_dir?: string }>;
}) {
  const { seriesId, sessionId } = await params;
  const { search, sort_by, sort_dir } = await searchParams;
  // ...
  const ticketsRes = await listSessionTicketsAdmin(sid, {
    search,
    sortBy: sort_by === "name" ? "name" : undefined,
    sortDir: sort_dir === "asc" ? "asc" : undefined,
  });
  // ...pass search/sort_by/sort_dir sebagai initial props ke <SessionLive />
}
```

### 3. `session-live.tsx` — UI kontrol

Tambah search `Input` (debounced ~300ms) + sort `Select` di header (dekat capacity cards), yang meng-update
URL query params via `router.replace` supaya `page.tsx` re-fetch dari server (pola URL-driven filter, mirip
`admin-payment-filter.md` tapi pakai text input + debounce, bukan tombol filter langsung):

```tsx
const [searchValue, setSearchValue] = useState(initialSearch ?? "");

useEffect(() => {
  const handle = setTimeout(() => {
    const qs = new URLSearchParams(window.location.search);
    if (searchValue) qs.set("search", searchValue);
    else qs.delete("search");
    router.replace(`?${qs.toString()}`, { scroll: false });
  }, 300);
  return () => clearTimeout(handle);
}, [searchValue]);
```

Sort `Select` (4 opsi: Nama A-Z, Nama Z-A, Terbaru, Terlama) langsung update URL param `sort_by`/`sort_dir`
tanpa debounce (`onValueChange` → `router.replace`).

Karena data sudah difilter+diurutkan dari API, logic split tab existing (`offlineTickets`, `onlineTickets`,
`active`, `attended` — line 319-333) tidak perlu diubah, tinggal beroperasi di atas array `tickets` yang baru.

---

## Files yang Diubah

| Repo | File |
|---|---|
| `tj-api` | `internal/db/queries/tickets.sql` |
| `tj-api` | `internal/domain/ticket/entity.go` |
| `tj-api` | `internal/repository/ticket/repository.go` (+ `mapper.go` kalau perlu helper baru) |
| `tj-api` | `internal/delivery/http/ticket/handler.go` |
| `tj-api` | `internal/usecase/ticket/admin_list.go` (verifikasi passthrough) |
| `tj-api` | `internal/db/` (generated — via `make sqlc`) |
| `tj-api` | `docs/swagger.json` (generated — via `make swagger`) |
| `terangjakarta-web-frontend` | `src/lib/tj-api/tickets.ts` |
| `terangjakarta-web-frontend` | `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/page.tsx` |
| `terangjakarta-web-frontend` | `src/app/(admin)/admin/[seriesId]/sessions/[sessionId]/session-live.tsx` |

---

## Verification

1. `GET /admin/sessions/{id}/tickets` tanpa param → urutan & isi sama seperti sebelum perubahan (tidak
   regresi).
2. `GET /admin/sessions/{id}/tickets?search=budi` → hanya ticket dengan `user_name` mengandung "budi"
   (case-insensitive) yang muncul.
3. `GET /admin/sessions/{id}/tickets?sort_by=name&sort_dir=asc` → items terurut nama A-Z.
4. `GET /admin/sessions/{id}/tickets?sort_by=name&sort_dir=desc` → items terurut nama Z-A.
5. `GET /admin/sessions/{id}/tickets?sort_by=invalid&sort_dir=invalid` → fallback ke default
   (`created_at DESC`), tidak error 400.
6. Buka `/admin/:seriesId/sessions/:sessionId` dengan sesi yang punya banyak peserta: ketik nama di search
   box → tabel di semua tab (Offline Registered/Attended, Online) ter-filter sesuai, tidak perlu reload
   manual (debounced).
7. Ganti sort dropdown ke tiap 4 opsi → urutan tabel berubah sesuai, tab aktif tetap sama (tidak reset ke tab
   pertama).
8. Search + sort dikombinasikan (mis. search "budi" + sort nama Z-A) → kedua filter berlaku bersamaan.
