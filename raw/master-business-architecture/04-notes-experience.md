# Notes Experience Baseline — Hybrid Notes, External Link & Share Card

**Version:** v1.6 Master Baseline
**Status:** Master Baseline  
**Purpose:** Menetapkan strategi catatan peserta yang low-budget, fleksibel, punya historical value, tidak memaksa desain aplikasi, dan tetap mendukung promosi organik.

---

## 1. Keputusan Produk

Notes Experience **tidak boleh diposisikan sebagai editor berat** seperti Notion, Canva, Google Docs, atau social media. Peserta sudah punya tools dan selera desain masing-masing.

Namun notes juga **tidak boleh hanya berupa external link**, karena link dari sosial media atau tools pihak ketiga dapat hilang, dihapus, expired, berubah menjadi private, atau tidak bisa dibuka lagi.

Baseline yang digunakan adalah **hybrid notes**:

1. peserta dapat menulis catatan ringan di aplikasi;
2. aplikasi menyimpan judul dan ringkasan/cuplikan catatan agar historical tetap terbaca;
3. peserta dapat menambahkan external note link dari Notion, Canva, Google Docs, Instagram, atau tools lain;
4. external link bersifat referensi tambahan, bukan satu-satunya source of history;
5. share/reflection card tetap opsional;
6. upload bebas untuk file/gambar catatan tidak masuk MVP.

---

## 2. Kenapa Tidak Hanya External Link?

| Risiko External Link | Dampak |
|---|---|
| IG Story hilang setelah 24 jam | Catatan tidak bisa dilihat lagi dari aplikasi. |
| Link dihapus pemiliknya | History event di aplikasi menjadi kosong/tidak berguna. |
| Profile berubah private | Link tidak bisa dibuka oleh peserta atau reviewer. |
| Google Docs/Canva access ditutup | Catatan tidak accessible. |
| Link broken/expired | Aplikasi tidak punya backup isi catatan. |

Karena itu, aplikasi tetap harus menyimpan minimal:

- nama event;
- tanggal event;
- judul catatan;
- ringkasan/cuplikan catatan;
- external link jika ada;
- status visibility.

---

## 3. Kenapa Tidak Upload Bebas?

Upload bebas untuk catatan **tidak masuk MVP**.

| Risiko | Dampak |
|---|---|
| Storage cepat penuh | Menambah biaya Cloudflare R2/server. |
| File besar | Membebani upload/download. |
| Moderasi sulit | Admin harus cek gambar/file manual. |
| Desain tidak seragam | Public wall bisa terlihat berantakan. |
| Risiko konten tidak pantas | Butuh report/moderation lebih berat. |
| Sulit dicari | Gambar tidak searchable seperti teks/link. |

Upload tetap boleh untuk konteks resmi:

- flyer event;
- foto speaker/MC;
- materi PDF;
- dokumentasi event oleh admin/content team;
- file resmi dari pembicara.

Bukan untuk catatan bebas peserta pada MVP.

---

## 4. Notes MVP Scope

| Feature | MVP? | Catatan |
|---|---:|---|
| Private text note | ✅ | Catatan ringan di aplikasi. |
| Note title & summary | ✅ | Wajib agar historical tetap terbaca. |
| External note link | ✅ | Link Notion/Canva/GDocs/IG/post/dll sebagai referensi tambahan. |
| Edit/delete note | ✅ | Basic control. |
| Visibility private/shared | ✅ | Default PRIVATE. |
| Broken link indicator | ⚠️ P2 | Menandai link tidak tersedia tanpa menghapus historical note. |
| Share card 9:16 | ⚠️ P2 | Opsional setelah core stabil. |
| Download PNG | ⚠️ P2 | Share manual ke IG/WA Story. |
| Public notes wall | ❌ P3 | Perlu moderation. |
| Upload image/PDF by participant | ❌ Later | Bukan MVP. |
| AI rewrite/caption | ❌ Later | Bisa mahal/tone risk. |
| Direct Instagram API publish | ❌ Later | Rumit dan tidak perlu untuk awal. |

---

## 5. User Flow

### 5.1 Catatan Teks di Aplikasi

```text
Peserta login via OTP / buka menu Profile
↓
Pilih event yang diikuti
↓
Buka Catatan
↓
Isi judul + ringkasan/cuplikan + catatan teks
↓
Simpan private
↓
Opsional: tambah external link / generate card
```

### 5.2 External Note Link

```text
Peserta membuat catatan di tools lain
(Notion / Canva / Google Docs / Instagram / dll)
↓
Copy link
↓
Paste ke Catatan
↓
Tambahkan judul/caption/ringkasan singkat
↓
Simpan private atau share sesuai pilihan
```

### 5.3 Reflection Card

```text
Peserta memilih kalimat/catatan
↓
Klik Buat Reflection Card
↓
Pilih template premium sederhana
↓
Generate 9:16 di frontend
↓
Download/share manual ke IG Story / WhatsApp Story
```

---

## 6. Data Model Conceptual

```text
notes
- id
- participant_id
- event_id
- title
- summary
- content
- external_note_url
- external_link_status: UNKNOWN | AVAILABLE | BROKEN | PRIVATE_OR_RESTRICTED
- visibility: PRIVATE | SHARED | PUBLIC_REVIEWED
- share_card_generated_at
- created_at
- updated_at
- deleted_at
```

Optional future:

```text
note_share_cards
- id
- note_id
- template_id
- image_url (optional, only if server-side stored)
- generated_at
```

MVP sebaiknya tidak perlu menyimpan hasil gambar jika bisa generate/download dari frontend.

---

## 7. Historical Rule

Walaupun external note link hilang atau tidak bisa dibuka, aplikasi tetap harus menampilkan minimal:

- nama event;
- tanggal event;
- judul catatan;
- ringkasan/cuplikan catatan;
- status link jika link tidak tersedia.

Dengan begitu, menu `Profile` tetap punya historical value dan tidak kosong hanya karena link pihak ketiga hilang.

---

## 8. Visibility Rules

| Visibility | Meaning | Access |
|---|---|---|
| PRIVATE | Default. Catatan hanya untuk peserta sendiri. | Participant only. |
| SHARED | Peserta memilih share ke same-event community. | Same-event participants + moderation. |
| PUBLIC_REVIEWED | Future. Tampil publik setelah review. | Public, jika disetujui. |

Rules:

1. Owner/admin tidak boleh membaca private notes.
2. Aggregate dashboard boleh menampilkan jumlah notes, bukan isi private notes.
3. Shared/public notes bisa dimoderasi oleh content/admin.
4. External link adalah user-controlled content; tampilkan warning bila dibuka publik.
5. Notes/share card tidak boleh menampilkan QR ticket, ticket code, WA/email, atau data sensitif.

---

## 9. Share Card Design Baseline

Karena peserta punya selera desain berbeda, template aplikasi harus:

- premium, minimal, tidak ramai;
- dark/warm Terang Jakarta style;
- tidak terlalu “AI banget”;
- 9:16 untuk IG Story/WA Story;
- tidak memaksa peserta menggunakan template;
- bisa hide/show nama peserta;
- tidak menampilkan PII.

### Isi Share Card yang Aman

```text
- Potongan catatan/refleksi
- Nama event
- Tanggal event
- Brand Terang Jakarta
- Nama peserta optional
- Tagline ringan optional
```

### Tidak Boleh Ada

```text
- QR ticket
- Ticket code
- Nomor HP
- Email
- Payment status
- Data check-in
```

---

## 10. UI Wording

Opsi nama fitur:

| Nama | Kesan |
|---|---|
| Catatan | Paling jelas dan aman. |
| Catatan Cahaya | Lebih emosional/brandable. |
| Reflection Notes | Modern tapi agak English. |
| Event Notes | Netral. |
| Reflection Card | Cocok untuk fitur share card. |

Rekomendasi baseline:

- Menu utama: **Catatan**
- Fitur card: **Reflection Card**
- Copywriting ringan: “Simpan pelajaran kecil dari event ini.”

---

## 11. Acceptance Criteria

- [ ] Peserta bisa membuat catatan private per event.
- [ ] Peserta wajib/diarahkan menyimpan minimal title + summary agar history tidak bergantung pada link luar.
- [ ] Peserta bisa menyimpan external note URL sebagai referensi tambahan.
- [ ] External note URL divalidasi sebagai URL.
- [ ] Default visibility adalah PRIVATE.
- [ ] Owner/Admin tidak bisa membuka isi private notes.
- [ ] Peserta bisa edit/delete catatan sendiri.
- [ ] Jika note dishare, user memberi consent eksplisit.
- [ ] Shared note bisa di-hide admin/content.
- [ ] Jika external link hilang/broken/private, aplikasi tetap menampilkan historical note summary.
- [ ] Share/reflection card tidak mengandung PII/ticket QR.
- [ ] Upload bebas file catatan tidak tersedia di MVP.

---

## 12. Decision Gate: Kapan Public Notes Wall Dibuka?

Public Notes Wall baru boleh dibuka jika:

- [ ] Private notes sudah stabil.
- [ ] Moderation flow sudah ada.
- [ ] Report/hide flow sudah ada.
- [ ] Privacy copy sudah jelas.
- [ ] Admin/content team siap mengawasi.
- [ ] Tidak ada kebocoran PII.

Sebelum syarat itu terpenuhi, cukup pakai private notes + summary + external link + manual share.

---

[← Back to Master Index](00-master-index.md)
