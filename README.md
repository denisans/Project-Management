# PM Tracker

Sistem tracking project untuk Project Manager yang memegang **banyak klien sekaligus**. Satu tempat untuk melihat semua project, backlog, jadwal go-live, kualitas (bug/QA), dokumen (MoM, PRD, FSD) dan beban kerja tim lintas klien.

> Status: **prototype v0.7.7** dengan data contoh. Semua nama klien, orang dan angka adalah fiktif.

## Cara membuka

Buka `index.html` langsung di browser (double-click). Tidak perlu install apa pun.

- `index.html`: versi terbaru
- `versions/v0.1/`, `versions/v0.2/`, `versions/v0.3/`, `versions/v0.4/`, `versions/v0.5/`, `versions/v0.5.1/`, `versions/v0.6/`, `versions/v0.7/`, `versions/v0.7.1/`, `versions/v0.7.2/`, `versions/v0.7.3/`, `versions/v0.7.4/`, `versions/v0.7.5/`, `versions/v0.7.6/`, `versions/v0.7.7/`: salinan tiap versi untuk perbandingan atau rollback

## Isi dokumentasi

| Dokumen | Isi |
|---|---|
| [docs/SISTEM.md](docs/SISTEM.md) | Penjelasan sistem: struktur data, setiap menu, cara simulasi go-live dihitung |
| [docs/WORKFLOW.md](docs/WORKFLOW.md) | Alur kerja: dari MoM sampai go-live, integrasi GitHub, aturan branch/commit, versioning |
| [CHANGELOG.md](CHANGELOG.md) | Perubahan di setiap versi |

## Ringkasan fitur (v0.7.7)

- **Dashboard portfolio**: ringkasan semua klien, kesehatan project, tugas terlambat, S-curve, top performer. Semua angka, grafik, dan kartu bisa diklik untuk melihat daftar tugas di baliknya.
- **Perlu perhatian otomatis**: disusun dari data (project berisiko, bug kritis, tugas terlambat yang menahan tugas lain, over-alokasi, PRD menunggu persetujuan), bisa di-scroll dan dibuka semua.
- **S-curve dengan filter**: seluruh portfolio, per klien, per project, atau bandingkan beberapa project sekaligus, dengan angka saat kursor diarahkan.
- **Jadwal tim**: timeline tugas lintas klien per Minggu berjalan, Bulan, 3 Bulan, atau Semester, dengan navigasi periode, garis hari ini dan target go-live.
- **Tambah tugas 3 langkah**: isi manual, dari teks/MoM, atau dari requirement PRD; PIC dan tenggat disarankan otomatis; dampak ke go-live dan peringatan tampil sebelum disimpan.
- **MoM → PRD dibantu Claude**: chat dengan Claude langsung di tracker, PRD disetujui tersimpan permanen dengan versi di Ruang project. Bisa dilanjutkan di percakapan Claude untuk dijadikan artifact dokumen dan di-push ke GitHub.
- **Per project**: Board, Tabel, Kalender, Timeline/Gantt, QA & bugs, Simulasi go-live.
- **Detail tugas**: status, PIC, checklist 7 tahap SDLC, persetujuan, lampiran PRD/FSD, aktivitas GitHub.
- **Docs**: MoM → Discovery → PRD → FSD (memakai skill Gyrospec), Retrospective, Checklist BAST.
- **Members**: alokasi setiap orang lintas klien, deteksi over-alokasi.
- **Tugas saya**: action item PM lintas klien.
- **Mode gelap & terang**.

## Roadmap

| Versi | Fokus |
|---|---|
| v0.1 | Prototype pertama: dashboard, Gantt, simulasi, backlog, QA, MoM |
| v0.2 | Desain baru gelap/terang, board/tabel/kalender, detail tugas, Docs, Members |
| v0.3 | Jadwal tim multi-periode: Minggu berjalan, Bulan, 3 Bulan, Semester |
| v0.4 | Dashboard interaktif (semua elemen bisa diklik) dan filter S-curve per klien/project |
| v0.5 | Perlu perhatian otomatis + scroll, Tugas berjalan geser ke samping, tombol Lihat semua |
| v0.6 | Alur Tambah tugas 3 langkah dengan saran PIC/tenggat dan cek dampak go-live |
| v0.7 | Ruang project + MoM → PRD dibantu Claude, PRD berversi tersimpan permanen |
| v0.7.1 | Mode terang baru, tambah klien / project / sub project, tersimpan permanen |
| v0.7.2 | Mode terang profesional (Slate + Indigo) |
| v0.7.3 | Anggaran, mandays, EVM, dampak delay, fase PMI |
| v0.7.4 | CRUD anggota, beban kerja per peran, edit project dan alokasi |
| v0.7.5 | Rancangan anggaran: gaji, fase, kontrak, profit, pajak, termin, realisasi |
| v0.7.6 | PPMP: anggaran mulai dari harga kontrak |
| v0.7.7 | Tombol + di judul Klien & project (klien, project, sub project) |
| v0.8 | MVP: login, database, sinkron GitHub (`.gyro/`, commit, PR), MoM diproses sungguhan |
| v0.9 | Bug triage otomatis dari GitHub Actions, traceability matrix nyata |
| v1.0 | Laporan mingguan otomatis, portal klien read-only, simulasi belajar dari data aktual |
