# Official Recap & Community Highlights Baseline

**Version:** v1.6 Master Baseline
**Status:** Master Baseline  
**Purpose:** Menetapkan cara platform menampilkan catatan resmi pembuat acara dan momen peserta tanpa membuka upload bebas yang boros storage dan berat moderasi.

---

## 1. Keputusan Produk

Catatan/konten event dibagi menjadi tiga kategori agar tidak membingungkan:

| Jenis | Pemilik | Fungsi | Default |
|---|---|---|---|
| Private Notes | Peserta | Catatan pribadi peserta | Private |
| Official Recap | Pembuat acara/panitia/content team | Rangkuman resmi event | Published by admin |
| Community Highlights | Peserta, dikurasi panitia | Social proof, momen, tag sosmed, promosi komunitas | Review first |

Official Recap dan Community Highlights **bukan pengganti private notes**. Private notes tetap milik peserta dan tidak boleh dibaca owner/admin tanpa consent.

---

## 2. Official Recap

Official Recap adalah catatan resmi dari pembuat acara/panitia setelah event.

Isi yang disarankan:

```text
- rangkuman materi
- poin penting pembicara
- quote resmi/terkurasi
- link materi
- link dokumentasi
- Q&A terpilih
- praktik kecil setelah event
- ajakan event berikutnya
```

### Acceptance Criteria

- [ ] Owner/Admin/Content dapat membuat Official Recap per event.
- [ ] Official Recap dapat dipublish/unpublish.
- [ ] Official Recap tampil di halaman post-event dan/atau Moments.
- [ ] Official Recap tidak mengambil private notes peserta.
- [ ] Link materi/dokumentasi mengikuti consent pembicara/content.

---

## 3. Community Highlights

Community Highlights adalah momen yang berasal dari peserta atau sosial media, tetapi dipilih/dikurasi oleh panitia/content team sebelum tampil di aplikasi.

Contoh:

```text
Peserta posting IG Story / IG Post / TikTok / LinkedIn
↓
Peserta tag Terang Jakarta atau submit link
↓
Panitia/content review
↓
Panitia publish sebagai Community Highlight
↓
Peserta lain bisa lihat dan like di aplikasi
```

### 3.1 MVP Scope

| Feature | MVP? | Catatan |
|---|---:|---|
| Admin input social link | ✅ | Panitia copy link dari IG/TikTok/LinkedIn/dll. |
| Caption/summary manual | ✅ | Agar historical tetap ada walaupun link hilang. |
| Optional compressed thumbnail | ✅ terbatas | Hanya admin/content, bukan upload bebas peserta. |
| Participant submit link | P2 | Peserta kirim link, status pending review. |
| Like highlight | P2 | Ringan, cukup DB row. |
| Comment | ❌ | Tidak MVP karena moderation risk. |
| User upload bebas | ❌ | Tidak MVP karena storage dan safety risk. |
| Auto import Instagram API | ❌ | Tidak MVP karena approval/API complexity. |

---

## 4. Link vs Snapshot Rule

| Konten | Baseline |
|---|---|
| IG Story | Link bisa hilang 24 jam; jika mau tampil permanen, panitia boleh upload compressed snapshot setelah izin. |
| IG Post/TikTok/LinkedIn | Simpan link + caption + metadata. |
| Canva/Notion/GDocs | Simpan link + title + summary; akses bisa berubah. |
| Dokumentasi resmi | Upload oleh admin/content ke R2 jika diperlukan. |

Aplikasi wajib menyimpan minimal metadata agar historical tetap terbaca meskipun link luar hilang:

```text
event_id
source_type
source_url
title
caption
account_name
thumbnail_url optional
status
like_count
created_at
updated_at
```

---

## 5. Like Rule

Like pada Community Highlights boleh dibuat karena ringan dan dapat meningkatkan engagement.

Rules:

```text
1 user = 1 like per highlight
Unlike boleh disediakan
Like count tampil aggregate
Tidak ada comment pada MVP
```

Conceptual model:

```text
event_highlight_likes
- id
- highlight_id
- user_id
- created_at
```

---

## 6. Moderation & Consent

- [ ] Highlight tidak otomatis publish tanpa review.
- [ ] Konten peserta yang diambil dari story/posting perlu izin atau minimal clear opt-in/tag policy.
- [ ] Jika peserta minta take down, content admin dapat hide/unpublish.
- [ ] Tidak boleh menampilkan nomor HP, email, QR ticket, ticket code, atau payment info.
- [ ] Comment bebas tidak dibuka sampai moderation siap.

---

## 7. Menu Placement

Community Highlights tampil di:

```text
Moments
├── Official Recap
├── Community Highlights
├── Q&A Terpilih
└── Dokumentasi
```

Private Notes tetap di:

```text
Profile
└── Catatan
```

---

---

[← Back to Master Index](00-master-index.md)
