# Speaker, MC Directory & Community Collaboration Baseline

**Version:** v1.6 Master Baseline
**Status:** Master Baseline  
**Purpose:** Menetapkan modul portfolio pembicara/MC dan arah kolaborasi komunitas tanpa langsung menjadi marketplace/multi-tenant berat.

---

## 1. Product Decision

Speaker dan MC bukan hanya atribut event. Mereka adalah bagian dari **community growth asset**. Platform perlu menyimpan riwayat mereka agar Owner dapat menjawab:

1. Pernah mengisi event apa saja?
2. Temanya apa?
3. Audiensnya seperti apa?
4. Formatnya offline/online/hybrid?
5. Cocok untuk event formal, santai, anak muda, atau kelas tertentu?
6. Feedback peserta/panitia seperti apa?
7. Bisa dipakai lagi untuk event apa?
8. Bisa direkomendasikan untuk komunitas partner?

---

## 2. Speaker & MC Directory Scope

### 2.1 Basic Profile

| Field | Description |
|---|---|
| Name | Nama speaker/MC. |
| Role | Speaker, MC, Host, Moderator, Teacher, Trainer. |
| Photo | Foto profil; upload oleh admin/content. |
| Bio | Bio singkat. |
| Topics | Tema/keahlian. |
| Social links | Instagram/LinkedIn/website optional. |
| Contact for collaboration | Optional dan hanya jika disetujui. |
| Public visibility | Public/private/reviewed. |

### 2.2 Event History

| Field | Description |
|---|---|
| Event name | Nama event/sesi. |
| Date | Tanggal event. |
| Role in event | Speaker/MC/moderator/dll. |
| Theme | Tema yang dibawakan. |
| Audience size | Pendaftar/hadir aggregate. |
| Format | Offline/online/hybrid. |
| Community | Terang Jakarta/partner/community. |
| Documentation | Link/foto/video jika approved. |
| Feedback summary | Aggregate only. |

### 2.3 Internal Review

Internal review hanya untuk Owner/Admin.

| Field | Description |
|---|---|
| Audience fit | Cocok untuk audiens apa. |
| Communication style | Santai, formal, storytelling, energetic, calm, dll. |
| Strength | Kelebihan utama. |
| Watch out | Catatan agar briefing lebih baik. |
| Reuse recommendation | Cocok dipakai lagi untuk event apa. |
| Internal rating | Optional, tidak tampil publik. |
| Review by | Owner/Admin/Panitia. |

---

## 3. Public Portfolio vs Internal Review

| Area | Public Portfolio | Internal Review |
|---|---|---|
| Audience | Publik/partner | Owner/Admin internal |
| Content | Bio, topics, selected events, public docs | Evaluasi, catatan, rekomendasi |
| Consent | Wajib consent | Internal only |
| Risk | Salah expose data/claim | Lebih aman, tapi tetap jaga etika |
| Use case | Promosi & kolaborasi | Pemilihan speaker/MC berikutnya |

---

## 4. Rundown Event Baseline

Rundown acara adalah fitur operasional untuk membantu owner, admin, panitia, MC, dan speaker menjalankan event dengan rapi.

Rundown bukan fitur peserta umum. Peserta cukup melihat jadwal ringkas jika diperlukan, sedangkan detail cue internal hanya untuk panitia/MC/speaker.

### 4.1 Isi Rundown

| Field | Description |
|---|---|
| Time | Jam mulai/selesai setiap agenda. |
| Agenda title | Nama segmen acara. |
| Segment type | Opening, materi, Q&A, break, closing, sponsor/partner mention, dll. |
| PIC | Penanggung jawab segmen. |
| MC cue | Kalimat/arah transisi untuk MC. |
| Speaker cue | Catatan untuk pembicara. |
| Panitia notes | Catatan internal hari-H. |
| Visibility | Internal, MC, speaker, public summary. |

### 4.2 Akses Rundown

| Role | Access |
|---|---|
| Owner/Admin | Create, edit, publish internal rundown. |
| Panitia | View/edit terbatas sesuai event assigned. |
| MC | View rundown, MC cue, speaker intro, transition notes. |
| Speaker | View session time, topic, Q&A slot, material cue. |
| Peserta | Hanya lihat jadwal ringkas jika event page membutuhkan. |
| Partner | Hanya lihat public summary jika disetujui. |

### 4.3 Acceptance Criteria

- [ ] Owner/Admin dapat membuat rundown per event.
- [ ] Setiap item rundown memiliki waktu, agenda, PIC, dan visibility.
- [ ] MC dapat melihat rundown dan MC cue tanpa melihat PII peserta.
- [ ] Speaker dapat melihat slot dan catatan yang relevan dengan sesinya.
- [ ] Panitia dapat melihat rundown hari-H.
- [ ] Public event page hanya menampilkan agenda ringkas jika diaktifkan.
- [ ] Perubahan rundown tercatat dalam audit log bila dilakukan setelah publish.

---

## 5. MC Dashboard Baseline

MC boleh mendapat dashboard khusus untuk hari-H, tetapi tetap no PII.

### MC Can See

- event brief;
- rundown;
- speaker profile;
- audience snapshot aggregate;
- check-in count aggregate;
- curated questions;
- MC cue notes;
- previous event summary;
- panitia notes for MC.

### MC Cannot See

- nomor HP peserta;
- email peserta;
- raw participant list;
- private notes;
- payment details;
- internal admin/export.

---

## 6. Speaker Portal Baseline

Speaker portal memakai magic link agar tidak perlu akun kompleks.

Speaker can see:

- event brief;
- audience aggregate;
- questions/top-voted/curated;
- material upload;
- material consent;
- feedback summary after event;
- own public profile preview.

Speaker cannot see:

- PII peserta;
- private notes;
- finance;
- raw exports;
- internal notes tentang dirinya, kecuali owner memutuskan share.

---

## 7. Community Collaboration Baseline

Arah jangka panjangnya: platform dapat dipakai untuk kolaborasi antar komunitas. Tetapi jangan langsung dibuka bebas seperti marketplace/eventbrite.

### Collaboration Stages

| Stage | Name | Description | Access |
|---|---|---|---|
| 1 | Internal Only | Hanya Terang Jakarta internal. | Full access hanya internal. |
| 2 | Partner Event | Komunitas lain menjadi partner/co-host dalam event Terang. | No dashboard full. |
| 3 | Community Profile | Partner punya profil publik dan riwayat kolaborasi. | Public profile curated. |
| 4 | Limited Community Workspace | Komunitas tertentu bisa kelola event sendiri. | Scoped dashboard. |
| 5 | Multi-Community Platform | Banyak komunitas memiliki workspace masing-masing. | Governance mature. |

---

## 8. Partner Event Rules

Pada Stage 2, partner community boleh muncul di event page sebagai:

- co-host;
- collaborator;
- supporting community;
- venue/community partner.

Partner tidak otomatis mendapat akses ke:

- participant raw data;
- WA/email peserta;
- finance;
- private notes;
- admin configuration.

Partner boleh mendapat:

- public event recap;
- aggregate attendance;
- public documentation;
- agreed collaboration summary.

---

## 9. Community Profile Future

Community profile dapat memuat:

- nama komunitas;
- logo;
- deskripsi;
- fokus kegiatan;
- riwayat kolaborasi;
- event publik terpilih;
- dokumentasi;
- contact collaboration jika disetujui.

Tidak boleh memuat data peserta tanpa consent.

---

## 10. Acceptance Criteria

### Speaker/MC Directory

- [ ] Speaker/MC memiliki profile entity.
- [ ] Event dapat menghubungkan speaker/MC dengan role tertentu.
- [ ] Riwayat event speaker/MC dapat dilihat Owner/Admin.
- [ ] Public profile hanya tampil jika visibility disetujui.
- [ ] Internal review tidak tampil publik.
- [ ] Speaker/MC event history tidak menampilkan PII peserta.

### MC Dashboard

- [ ] MC bisa melihat event brief dan rundown.
- [ ] MC bisa melihat audience aggregate.
- [ ] MC tidak bisa melihat WA/email peserta.
- [ ] MC tidak bisa melihat private notes.
- [ ] MC bisa melihat curated Q&A.

### Community Collaboration

- [ ] Event dapat menampilkan partner/co-host.
- [ ] Partner tidak otomatis mendapat dashboard penuh.
- [ ] Data yang dibagikan ke partner hanya aggregate/public.
- [ ] Community workspace tidak dibuka sebelum internal platform stabil.

---

## 11. Deferred Decisions

| Decision | Deferred Until |
|---|---|
| Marketplace speaker/MC | Setelah directory dan internal review stabil. |
| Booking speaker/MC oleh komunitas luar | Setelah governance & agreement siap. |
| Pricing/fee management | Setelah paid event/payment matang. |
| Community self-service workspace | Setelah role scope dan support model matang. |
| Public rating speaker/MC | Perlu pertimbangan etika dan moderasi. |

---

---

[← Back to Master Index](00-master-index.md)
