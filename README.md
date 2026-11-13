# PM Tracker

Sistem tracking project untuk Project Manager yang memegang **banyak klien sekaligus**. Satu tempat untuk melihat semua project, backlog, jadwal go-live, kualitas (bug/QA), dokumen (MoM, PRD, FSD) dan beban kerja tim lintas klien.

> Status: **prototype v0.2** dengan data contoh. Semua nama klien, orang dan angka adalah fiktif.

## Cara membuka

Buka `index.html` langsung di browser (double-click). Tidak perlu install apa pun.

- `index.html`: versi terbaru
- `versions/v0.1/`, `versions/v0.2/`: salinan tiap versi untuk perbandingan atau rollback

## Isi dokumentasi

| Dokumen | Isi |
|---|---|
| [docs/SISTEM.md](docs/SISTEM.md) | Penjelasan sistem: struktur data, setiap menu, cara simulasi go-live dihitung |
| [docs/WORKFLOW.md](docs/WORKFLOW.md) | Alur kerja: dari MoM sampai go-live, integrasi GitHub, aturan branch/commit, versioning |
| [CHANGELOG.md](CHANGELOG.md) | Perubahan di setiap versi |

## Ringkasan fitur (v0.2)

- **Dashboard portfolio**: ringkasan semua klien, kesehatan project, tugas terlambat, jadwal 8 hari, S-curve, top performer.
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
| v0.3 | MVP: login, database, sinkron GitHub (`.gyro/`, commit, PR), MoM diproses sungguhan |
| v0.4 | Bug triage otomatis dari GitHub Actions, traceability matrix nyata |
| v0.5 | Laporan mingguan otomatis, portal klien read-only, simulasi belajar dari data aktual |
