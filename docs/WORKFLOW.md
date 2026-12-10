# Alur Kerja (Workflow)

## 1. Alur project dari meeting sampai go-live

```
MoM meeting
   │  tempel di Docs → "Proses MoM"
   ▼
Keputusan + Action item + Risiko + Draft requirement
   │  action item masuk "Tugas saya" / tracker, risiko masuk RAID log
   ▼
Discovery  ──►  PRD  ──►  Prototype  ──►  FSD (Spec)  ──►  Breakdown tiket
 (gyro-discovery) (gyro-prd) (gyro-prototype) (gyro-spec)   (gyro-breakdown)
                    │ PM setujui    │ PM setujui    │ PM setujui
                    ▼
Tiket di repo: .gyro/<slug>/tickets/NN-<nama>.md
   │  tracker membaca folder ini → backlog, dependensi Gantt, requirement
   ▼
Development (branch + commit + PR)  ──►  Test otomatis (GitHub Actions)
   │                                          │ gagal → masuk Triage QA
   ▼                                          ▼
Code review → QA/SIT → Bug fixing → UAT → BAST → Go-live
```

Setiap gerbang (PRD, prototype, FSD) membutuhkan **persetujuan eksplisit** dari PM sebelum lanjut ke tahap berikutnya.

## 2. Hubungan dengan skill Gyrospec

Skill ada di `VisCode/skills/skills/gyrospec/`. Tracker tidak menggantikan skill, tetapi **membaca hasilnya**:

| Skill | Hasil di repo | Muncul di tracker sebagai |
|---|---|---|
| gyro-discovery | `.gyro/<slug>/discovery.md` | Dokumen Discovery |
| gyro-prd | `.gyro/<slug>/prd.md` (REQ-xxx, AC-xxx) | Dokumen PRD + kolom Requirement di tugas |
| gyro-spec | `.gyro/<slug>/spec.md` (Implements: REQ-xxx) | Dokumen FSD + traceability |
| gyro-breakdown | `.gyro/<slug>/tickets/*.md` (`refs`, `blocked_by`, `status`, `pr`) | Backlog, dependensi Gantt, status board |
| gyro-executing-plans | commit + PR | Aktivitas GitHub di detail tugas |

## 3. Aturan untuk tim developer (wajib supaya otomatisasi jalan)

1. **Branch** pakai ID tiket: `feat/nfp-104-cek-coverage`, `fix/nfp-110-template-wa`.
2. **Commit message** menyebut ID tiket: `NFP-104: validasi alamat tanpa kode pos`.
3. **Pull request** menyebut ID tiket di judul, dan isi kolom `pr` di file tiket.
4. **Test** ditulis dari acceptance criteria (AC-xxx) di PRD, dijalankan GitHub Actions di setiap push.

Tanpa ID tiket, tracker tidak bisa menghubungkan kode ke tugas.

## 4. Alur bug otomatis (rencana v0.4)

1. Developer push → GitHub Actions menjalankan test.
2. Test gagal → hasilnya dikirim ke tracker.
3. Claude membaca test yang gagal, commit dan PR, lalu mencocokkan ke tiket dan memberi tingkat keyakinan.
4. Bug masuk **Triage** dulu (tidak langsung backlog). PM/QA memilih **Terima** (jadi bug di tiket terkait) atau **Tolak** (ditandai flaky / false positive).

## 5. Ritme mingguan PM

| Kapan | Apa | Di menu |
|---|---|---|
| Setiap pagi | Cek "Perlu perhatian" dan tugas terlambat | Dashboard, Tugas saya |
| Setelah meeting | Tempel MoM, proses, setujui action item | Docs |
| Saat refinement | Setujui PRD/FSD, cek dependensi baru | Docs, Timeline |
| Saat klien tanya "kapan go-live?" | Jawab dengan P80, bukan P50 | Simulasi |
| Saat ada usulan tambah orang | Coba what-if dulu | Simulasi, Members |
| Akhir minggu | Laporan mingguan per klien, cek S-curve | Dashboard |
| Sebelum UAT | Checklist kesiapan UAT & BAST | Docs |

## 6. Versioning repo ini

Setiap perubahan disimpan sebagai versi bernomor agar mudah dikembalikan.

1. Salinan versi disimpan di `versions/vX.Y/index.html`, dan `index.html` di root selalu versi terbaru.
2. Catat perubahan di `CHANGELOG.md`.
3. Commit dengan pesan `vX.Y: ringkasan perubahan`, lalu beri tag:
   ```
   git tag vX.Y
   git push origin main --tags
   ```
4. **Rollback**:
   - Lihat versi lama tanpa mengubah apa pun: buka `versions/v0.1/index.html`.
   - Kembali ke versi lama di git: `git checkout v0.1` (kembali lagi: `git checkout main`).
   - Jadikan versi lama sebagai versi terbaru: salin `versions/v0.1/index.html` ke `index.html`, lalu commit sebagai versi baru.

## 7. Alur Tambah tugas

### Dari mana bisa dimulai
| Tombol | Yang otomatis terisi |
|---|---|
| **+ Tambah tugas** di header | Project yang sedang dibuka (kalau ada) |
| **+ Tambah tugas** di kolom Board | Project dan status awal sesuai kolom |
| Kartu **Tambah tugas** di Dashboard | – |
| Tombol **+** di tanggal Kalender | Project dan tenggat = tanggal itu |

### Langkah 1: Pilih cara
| Cara | Kapan dipakai | Hasil |
|---|---|---|
| **Isi manual** | Tugas kecil, bug, permintaan mendadak | Langsung ke form |
| **Dari teks / MoM** | Setelah meeting | Tempel notulen → sistem memecahnya jadi beberapa tugas (judul, tag, ukuran, PIC, tenggat, REQ). Centang yang mau dibuat, ubah judul bila perlu |
| **Dari requirement PRD** | Setelah PRD disetujui | Pilih REQ yang belum punya tiket → form terisi judul, project, tag, dan REQ |

### Langkah 2: Detail tugas
| Field | Aturan |
|---|---|
| Klien → Project | Wajib. Daftar project mengikuti klien yang dipilih |
| Judul | Wajib |
| Jenis | Fitur / Bug / Improvement / Spike. Bug membuat nama branch `fix/...` |
| Prioritas | High / Medium / Low |
| Tag pekerjaan | Frontend, Backend, Mobile, Data, Security. Menentukan warna dan PIC yang disarankan |
| Ukuran | S / M / L. Hari-orang tampil dari asumsi simulasi project |
| Requirement | REQ-xxx dari PRD. Opsional, tapi kosong memunculkan peringatan |
| Status awal | Default Backlog |
| Dependensi | Tugas lain di project yang harus selesai dulu |
| PIC | Disarankan otomatis: orang di tim project dengan peran yang cocok dan beban (alokasi + tugas terbuka) paling rendah. Muncul peringatan kalau alokasinya > 100% |
| Tenggat | Wajib. Disarankan dari simulasi jadwal (memperhitungkan dependensi dan beban tim). Bisa diubah; tombol "pakai saran" mengembalikannya |
| Deskripsi | Template user story + acceptance criteria |
| Checklist | 7 tahap SDLC dibuat otomatis |

### Langkah 3: Cek dampak & simpan
- **ID tiket otomatis** (nomor berikutnya di project, mis. NFP-117) dan **saran nama branch** (`feat/nfp-117-filter-tagihan-per-bulan`).
- **Dampak ke jadwal**: go-live P80 sebelum vs sesudah tugas ditambahkan, dan target go-live.
- **Peringatan**: tanpa requirement, PIC over-alokasi, tenggat tidak setelah dependensi selesai, forecast jadi lewat target.
- Opsi **buat file tiket di `.gyro/<project>/tickets/`** di repo GitHub.

### Setelah disimpan
- Tugas langsung muncul di Board, Tabel, Kalender, Timeline/Gantt, Jadwal tim, dan Dashboard.
- Forecast go-live dan status project dihitung ulang.
- Notifikasi muncul dengan tombol **Buka tugas**.
- (Versi nyata) PIC mendapat notifikasi, dan file tiket dibuat di repo.

## 8. MoM → PRD dibantu Claude

### Ruang project
Setiap project di tracker punya **Ruang project** (menu Docs, bagian atas daftar kiri). Isinya semua file project itu: MoM, Discovery (riwayat diskusi dengan Claude), PRD (dengan versi), dan catatan. File di sini **tersimpan permanen** dan menjadi bahan yang dibaca Claude setiap kali membantu project tersebut.

### Alur
```
Tempel MoM baru (pilih project, judul, isi) → Simpan
   │
   ├── "Buat PRD otomatis"  → draft PRD dari template (poin bernomor di MoM jadi REQ), status Draft
   │
   └── "✦ Dibantu Claude"   → panel chat terbuka
          1. Claude membaca MoM + file di ruang project + backlog project
          2. Claude mengajukan maks. 5 pertanyaan discovery, masing-masing dengan rekomendasi
          3. Anda menjawab / minta draft ("Buat draft PRD sekarang")
          4. Claude menulis PRD lengkap: Objective, Success Metrics, User Journey,
             Requirements (REQ/AC lanjut dari nomor terakhir), Di luar scope, Pertanyaan terbuka
          5. Revisi lewat chat atau tombol cepat (sederhanakan bahasa, perjelas AC)
          6. "Setujui draft terakhir sebagai PRD" → PRD vN tersimpan (status Disetujui)
             + riwayat diskusi tersimpan sebagai file Discovery
```

### Revisi dan versi
- Buka PRD di Ruang project → **✦ Revisi dengan Claude** → hasil yang disetujui menjadi **versi berikutnya** (v2, v3, ...). Versi lama tetap ada dan bisa dibuka dari baris "Versi".
- Chat per MoM/PRD ikut tersimpan, jadi bisa dilanjutkan kapan saja.

### Lanjutkan di Claude
Tombol **Lanjutkan di Claude ↗** memberi pesan siap tempel. Tempel di percakapan Claude (Cowork). Claude membaca ruang project langsung dari database tracker, merapikan PRD bersama Anda, lalu setelah Anda oke:
1. Menjadikan PRD **artifact dokumen** tersendiri (bisa dibagikan, unduh Word/PDF).
2. Push PRD ke GitHub di `.gyro/<project>/prd.md` (tanpa credit Claude).

### Catatan
- Pertama kali tracker memanggil Claude akan muncul permintaan izin. Pemakaian dihitung ke akun Claude Anda.
- Hanya pemilik dan editor artifact yang bisa menyimpan file di ruang project; orang yang diberi akses lihat hanya bisa membaca.
- Claude tidak bisa membuat Claude Project baru di claude.ai secara otomatis, jadi Ruang project di tracker yang berfungsi sebagai "project" per klien.

## 9. Tambah klien, project, dan sub project (v0.7.1)
1. Klik **Tambah project baru** di bawah sidebar, atau tombol **+** di samping nama klien.
2. Pilih jenis: **Project baru** (pilih klien yang ada atau buat klien baru dengan warna) atau **Sub project** (pilih project induk, klien mengikuti induk).
3. Isi nama, kode tiket (otomatis, bisa diubah), tanggal mulai dan target go-live, repo GitHub (opsional), lalu centang anggota tim dan atur alokasinya.
4. Project dibuat dengan backlog kosong. Isi lewat Docs (MoM → PRD) atau **+ Tambah tugas**. Forecast go-live dan S-curve muncul setelah ada backlog.
5. Sub project muncul menjorok di bawah induk. Di halaman Board induk ada kartu **Fase / modul** berisi progres tiap sub project dan total gabungan. Satu tingkat saja: sub project tidak punya sub project lagi.
6. Data buatan sendiri disimpan di database tracker (koleksi `workspace`). Hanya pemilik dan editor yang bisa menyimpan. Sinkron repo GitHub baru di v0.8.



## 10. Anggaran, mandays, dan dampak delay (v0.7.3)

1. Buka project lalu tab **Anggaran**, atau menu **Anggaran** di sidebar untuk ringkasan semua klien.
2. Biaya = jumlah orang x alokasi % x tarif harian peran x hari kerja + overhead harian. Tarif, overhead, penalti SLA, cadangan dan persentase tim tertahan bisa diubah di bagian Asumsi (nilai awal adalah contoh).
3. Anggaran disetujui = BAC + cadangan kontingensi. EVM: EV = BAC x progres, AC = EV / CPI, EAC = AC + (BAC - EV) / CPI.
4. Dampak delay = hari terlambat x (biaya tim tertahan + overhead) + penalti SLA (dibatasi persen BAC). Ditampilkan untuk P50 dan P80 beserta pemakaian cadangan.
5. Fase PMI berjalan otomatis dari tanggal dan progres, bisa diganti manual. Tiap fase punya checklist deliverable sebagai gate review.
6. Skenario what-if membandingkan tindakan (tambah orang, geser go-live, kurangi scope, dll.) berdasarkan total biaya tim tambahan + dampak delay.
7. Status: hijau jika proyeksi total <= BAC, kuning jika masih dalam anggaran disetujui, merah jika melebihi. Project merah muncul di Perlu perhatian.


## 11. Anggota, beban kerja, dan edit project (v0.7.4)

1. Menu **Members** → **+ Tambah anggota** atau **Ubah** di tiap baris. Peran menentukan tarif anggaran dan ambang beban.
2. Klik nama untuk detail: project yang bergantung pada orang itu, alokasi (ubah lalu **Simpan alokasi**), tugas rekan yang menunggu, dan penanda bila ia satu-satunya di perannya.
3. Beban kerja: Ringan (sampai 60% dari ideal), Pas (sampai ideal), Padat (sampai batas), Overload (di atas batas). Tugas terbuka di atas batas menaikkan satu tingkat. Ambang diatur lewat **Ambang beban**.
4. Di halaman project, **Ubah project** untuk mengubah nama, kode, repo, tanggal, tim dan alokasi. Anggota yang masih punya tugas terbuka harus dialihkan dulu sebelum dilepas.


## 12. Rancangan anggaran end to end (v0.7.5)

1. Data dasar: Ubah project (tanggal, tim, alokasi), menu Anggaran → Atur gaji (gaji per peran, beban %, hari kerja/bulan), Members → tarif khusus per orang.
2. Tab Anggaran → Rancangan, isi berurutan: (1) jadwal fase, (2) biaya tim dari gaji, (3) overhead, cadangan, biaya non-tim, (4) anggaran per fase → Modal = biaya rencana + cadangan.
3. (5) Kontrak dan profit: target margin → harga minimum = modal ÷ (1 − margin); atau isi nilai kontrak (sebelum PPN) → margin dan profit. PPN dan PPh 23 dihitung terpisah.
4. (6) Deadline: lampu Aman/Terlambat/Rugi dan batas delay dalam hari kerja. (7) Termin dan arus kas: termin per akhir fase, mundur bila terlambat, modal kerja yang dibutuhkan.
5. Saat berjalan: tab Realisasi untuk catat pengeluaran; tab Pemantauan memakai realisasi untuk AC, CPI, EAC; profit proyeksi = kontrak − (EAC + biaya delay).


## 13. PPMP: anggaran mulai dari harga (v0.7.6)

1. Saat Tambah/Ubah project pilih Mulai dari harga (PPMP) dan isi nilai kontrak sebelum PPN (mis. 2000000000).
2. Tab Anggaran → Rancangan → kartu 0 PPMP: atur % per pos (total 100%), % per fase, dan % per peran (opsional).
3. Baca: plafon biaya = kontrak − profit; rencana vs pagu per pos/fase/peran; mandays dan orang maksimal; tanggal selesai maksimal.
4. Klik Jadikan PPMP baseline anggaran agar EVM, lampu deadline, dan arus kas memakai pagu PPMP.
5. Catat realisasi; pos atau fase yang lewat 80% pagu muncul di Perlu perhatian.


> v0.7.7: klik + di samping judul KLIEN & PROJECT untuk memilih Klien baru, Project baru, atau Sub project.
