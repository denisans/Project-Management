# Penjelasan Sistem

## 1. Struktur data

```
Workspace (Denis)
└── Klien / Perusahaan          contoh: PT Nusantara Fiber, Bank Arunika
    └── Project                  contoh: Portal Pelanggan Fiber (kode NFP)
        ├── Backlog / Tugas      NFP-101, NFP-102, ... (dari .gyro/tickets/ di repo)
        │   └── 7 tahap SDLC     Analisis → UI/UX → Development → Code review → QA/SIT → Bug fixing → UAT
        ├── Bug                  dari test otomatis (GitHub Actions) setelah lolos triage
        ├── Dokumen              MoM, PRD, FSD, Retrospective, Checklist
        └── Tim                  orang + % alokasi di project ini
```

Data setiap klien dipisah. Klien yang saling bersaing (misalnya dua operator telco) tidak boleh melihat data satu sama lain.

Setiap tugas menyimpan: ID, judul, status, ukuran (S/M/L), prioritas, PIC, tenggat, requirement (REQ-xxx dari PRD), dependensi (tugas yang harus selesai dulu) dan tag jenis pekerjaan (Frontend, Backend, Mobile, Data, Security).

Status tugas: `Backlog → To Do → In Progress → Review → QA → Done`.

## 2. Menu

### Dashboard (semua klien)
| Bagian | Fungsi |
|---|---|
| Ringkasan portfolio | Backlog terbuka, tugas terlambat, bug terbuka, jumlah project, dikerjakan, selesai |
| Progress mingguan | Tugas selesai per hari, minggu ini vs minggu lalu |
| Kesehatan project | Jumlah project On track / Waspada / Berisiko |
| Perlu perhatian | Disusun otomatis dari data: project berisiko atau berpotensi mundur, bug kritis, tugas terlambat (yang menahan tugas lain ditandai kritis), orang dengan alokasi > 100%, dan PRD/dokumen yang menunggu persetujuan. Diurutkan dari yang paling kritis, bisa di-scroll, tombol **Lihat semua (N)** membuka semua item di panel samping |
| Tugas berjalan | Semua tugas aktif (In Progress, Review, QA), urut dari tenggat terdekat. Geser ke samping atau pakai tombol ‹ ›. **Lihat semua (N)** membuka daftar lengkap per project |
| Jadwal tim | Timeline tugas lintas klien. Pilih periode **Minggu berjalan** (kolom harian Sen–Min), **Bulan** (kolom harian), **3 Bulan** (kolom mingguan) atau **Semester** (kolom bulanan). Tombol ‹ › menggeser periode, "Hari ini" kembali ke periode sekarang. Periode panjang dikelompokkan per project (3 tugas per project, tombol "Tampilkan semua"). Ada garis hari ini, penanda ◆ target go-live, tanda ◂ ▸ untuk tugas yang melewati batas periode, dan garis merah untuk tugas terlambat |
| Semua project | Kartu atau tabel: progress, target vs forecast go-live, status |
| S-curve | Rencana (baseline) vs aktual vs forecast. Filter chip: **Seluruh portfolio**, **per klien** (gabungan project klien itu), atau **per project**. Pilih 2–6 project untuk membandingkan kurvanya di satu sumbu waktu. Arahkan kursor untuk melihat persentase per minggu |
| Top performer | Tugas selesai per orang bulan ini |

**Aturan status project (RAG):**
- **Berisiko** jika SPI < 0,88, atau forecast P80 lewat target > 20 hari, atau bug kritis ≥ 3.
- **Waspada** jika SPI < 0,95, atau forecast P80 lewat target, atau ada bug kritis.
- **On track** selain itu.

### Per project
| Tab | Fungsi |
|---|---|
| Board | Kanban per status. Klik kartu untuk membuka detail tugas |
| Tabel | Daftar tugas dikelompokkan per status (bisa dilipat) |
| Kalender | Tenggat tugas per tanggal, libur nasional, target go-live |
| Timeline | Gantt: setiap tugas dipecah per tahap SDLC, panah dependensi, jalur kritis, baseline, garis hari ini, target dan forecast P80 |
| QA & bugs | Triage bug dari test otomatis (terima/tolak), metrik kualitas, traceability |
| Simulasi | Hitung ulang tanggal go-live dari komposisi tim dan asumsi |

### Docs
MoM bisa diproses menjadi keputusan, action item (masuk tracker), risiko (masuk RAID log) dan draft requirement. PRD punya tombol setujui / minta revisi. FSD menunjukkan requirement mana yang diimplementasikan setiap bagian.

### Members
Total alokasi setiap orang dari semua project. Lebih dari 100% berarti ada project yang akan tertunda.

### Tugas saya
Action item PM sendiri (dari MoM dan sistem) dan tugas tim yang terlambat.

### Elemen yang bisa diklik di Dashboard
| Elemen | Hasil klik |
|---|---|
| Angka backlog terbuka, tugas terlambat, dikerjakan, selesai | Panel daftar tugas, dikelompokkan per project |
| Angka bug terbuka | Daftar project dengan jumlah bug, klik untuk membuka QA & bugs |
| Kotak "Project" | Menggulir ke kartu Semua project |
| Titik hari di Progress mingguan | Tugas yang selesai (atau bertenggat) pada hari itu |
| On track / Waspada / Berisiko | Memfilter kartu Semua project (klik lagi atau ✕ untuk menghapus filter) |
| Item Perlu perhatian | Membuka QA project, detail tugas, atau halaman Members terkait |
| Tugas berjalan, tugas di Jadwal tim | Detail tugas |
| Header kolom Jadwal tim | Zoom ke minggu/bulan tersebut (di mode Minggu berjalan: daftar tugas aktif hari itu) |
| ◆ go-live di Jadwal tim | Timeline project |
| Nama di Top performer, avatar tim di header | Daftar tugas orang tersebut |
| Batang grafik bulanan | Tugas yang bertenggat di bulan itu |
| Lonceng | Panel notifikasi, setiap item bisa diklik |
| Nama klien di sidebar | Ringkasan klien: project, status, tugas terlambat |

Dari panel daftar, klik tugas untuk melihat detailnya, lalu tombol **‹ Kembali** untuk kembali ke daftar.

## 3. Cara simulasi go-live dihitung

1. **Effort per tugas** dari ukurannya (default S = 3, M = 7, L = 13 hari-orang, dikali faktor kompleksitas project).
2. **Dipecah per tahap** dengan porsi default: Analisis 10%, UI/UX 15%, Development 40%, Code review 5%, QA/SIT 15%, Bug fixing 10%, UAT 5%.
3. **Dijadwalkan ke orang**: setiap tahap memakai orang dari peran yang sesuai (BA, designer, developer, QA) yang paling cepat kosong. Alokasi % memperpanjang durasi. Tugas M/L di tahap development bisa dikerjakan 2–3 developer.
4. **Dependensi**: tugas baru mulai setelah tugas yang menjadi dependensinya selesai.
5. **Kalender kerja**: akhir pekan dan libur nasional/cuti bersama dilewati.
6. **Buffer deploy** ditambahkan (default 5 hari kerja).
7. **300 skenario (Monte Carlo)**: setiap tahap diberi variasi acak, bisa 15% lebih cepat sampai 70% lebih lambat. Hasilnya:
   - **P50**: 50% skenario sudah go-live di tanggal ini (angka tengah, jangan dijanjikan).
   - **P80**: 80% skenario sudah go-live (dipakai untuk komitmen ke klien).
8. **Realisme**: developer tambahan dihitung 75% produktif dan baru efektif setelah 6 hari kerja. Menambah orang tidak memotong waktu secara linear. Kalau hambatannya ada di jalur kritis (rantai dependensi), menambah orang tidak mempercepat go-live.

**Jalur kritis** = rantai tugas yang kalau terlambat, go-live ikut mundur. Ditandai garis merah di Gantt.

## 4. Teknologi

- **Prototype (sekarang)**: satu file HTML, CSS dan JavaScript murni, tanpa server. Data contoh ada di dalam file.
- **Rencana MVP (v0.3)**: aplikasi web (Next.js) + database (Postgres) + GitHub App untuk membaca repo klien + Claude untuk MoM → PRD/FSD dan triage bug.
