# Changelog

## v0.1 (13 Nov 2026)
- Dashboard portfolio: KPI, tabel semua project, S-curve, backlog per status, tren bug.
- Gantt per project dengan tahapan SDLC, dependensi, jalur kritis, baseline, target dan forecast P80.
- Simulasi go-live: komposisi tim, alokasi, porsi tahap, what-if, 300 skenario Monte Carlo, libur nasional.
- Backlog kanban, QA triage otomatis + traceability, MoM ke PRD/FSD (contoh statis).

## v0.2 (13 Nov 2026)
- Desain baru: mode gelap dengan kartu pastel + mode terang monokrom (tombol di sidebar).
- Dashboard baru: ringkasan, progress mingguan, kesehatan project, perlu perhatian, tugas berjalan, jadwal 8 hari, kartu project, top performer, grafik bulanan.
- Tab per project: Board, Tabel (grup per status), Kalender, Timeline/Gantt, QA & bugs, Simulasi.
- Panel detail tugas: status, PIC, checklist 7 tahap, persetujuan, lampiran, aktivitas GitHub.
- Halaman Docs (MoM, PRD, FSD, Retrospective, Checklist BAST), Members (alokasi lintas klien), Tugas saya.

## v0.2.1 (13 Nov 2026)
- Dokumentasi: README diperbarui, ditambah `docs/SISTEM.md` (penjelasan sistem) dan `docs/WORKFLOW.md` (alur kerja, aturan GitHub, versioning).

## v0.3 (10 Des 2026)
- Kartu "Jadwal 8 hari" diganti menjadi **Jadwal tim** dengan pilihan periode: Minggu berjalan, Bulan, 3 Bulan, Semester.
- Skala kolom menyesuaikan periode: harian, mingguan (W45, W46, ...), atau bulanan.
- Navigasi periode sebelum/berikutnya dan tombol "Hari ini".
- Garis hari ini, penanda target go-live per project, tanda tugas yang melewati batas periode, dan tanda tugas terlambat.
- Periode panjang dikelompokkan per project dengan tombol "Tampilkan semua".
- Tanggal mulai tugas yang sedang berjalan kini mundur sesuai progresnya, sehingga timeline lebih realistis.

## v0.4 (10 Des 2026)
- **Dashboard interaktif**: angka KPI, titik grafik mingguan, status kesehatan project, item Perlu perhatian, Top performer, avatar tim, lonceng notifikasi, batang grafik bulanan, header dan ◆ go-live di Jadwal tim, serta nama klien di sidebar kini bisa diklik.
- Panel daftar tugas di samping, dengan tombol "Kembali" setelah membuka detail tugas.
- **Filter S-curve**: seluruh portfolio, per klien, per project, atau bandingkan beberapa project. Tooltip angka saat kursor diarahkan.
- Filter kartu Semua project berdasarkan On track / Waspada / Berisiko.
- Perbaikan: klik di mana saja tidak lagi memuat ulang seluruh halaman (bug di tombol mode terang/gelap).

## v0.5 (10 Des 2026)
- **Perlu perhatian** kini disusun otomatis dari data: project berisiko/berpotensi mundur, bug kritis, tugas terlambat (yang menahan tugas lain ditandai kritis), over-alokasi anggota tim, dan PRD yang menunggu persetujuan. Diurutkan dari yang paling kritis.
- Daftar Perlu perhatian bisa di-scroll, dengan tombol **Lihat semua (N)** yang membuka semua item di panel samping. Setiap item bisa diklik.
- **Tugas berjalan** menampilkan semua tugas aktif dalam baris yang bisa digeser ke samping, dengan tombol ‹ › dan **Lihat semua (N)** yang membuka daftar per project.

## v0.5.1 (10 Des 2026)
- Perbaikan: bar di Jadwal tim tidak lagi muncul di atas panel detail tugas.
- Perbaikan: teks tanggal di bar yang pendek tidak lagi turun ke baris berikutnya dan menabrak bar lain.

## v0.6 (10 Des 2026)
- **Alur Tambah tugas 3 langkah**: pilih cara (manual, dari teks/MoM, dari requirement PRD) → detail tugas → cek dampak & simpan.
- Bisa dimulai dari header, kolom Board (status terisi), Dashboard, dan tanggal Kalender (tenggat terisi).
- PIC disarankan dari peran dan beban kerja terendah, tenggat disarankan dari simulasi jadwal.
- Sebelum simpan: ID tiket otomatis, saran nama branch GitHub, pergeseran go-live P80, dan peringatan.
- Tugas baru langsung tampil di semua tampilan dan forecast dihitung ulang. Notifikasi dengan tombol "Buka tugas".
- Dokumentasi alur di `docs/WORKFLOW.md` bagian 7.

## v0.7 (10 Des 2026)
- **Ruang project** di menu Docs: file per project (MoM, Discovery, PRD berversi) yang tersimpan permanen di database tracker.
- **Tempel MoM baru** untuk project mana pun.
- **✦ Dibantu Claude**: chat dengan Claude langsung di tracker. Claude membaca MoM dan file project, mengajukan pertanyaan discovery, menyusun PRD, dan merevisi lewat chat. Draft yang disetujui disimpan sebagai PRD vN.
- **Buat PRD otomatis**: draft PRD dari template tanpa Claude.
- **Revisi dengan Claude** membuat versi PRD berikutnya; versi lama tetap bisa dibuka.
- **Lanjutkan di Claude**: pesan siap tempel untuk melanjutkan di percakapan Claude, lalu dijadikan artifact dokumen dan di-push ke GitHub.

## v0.7.1 (10 Des 2026)
- Mode terang didesain ulang: latar putih bersih, aksen ungu, kartu pastel, kartu ringkasan bergradasi, bayangan lembut, grafik berwarna.
- Tambah klien, project, dan sub project (fase / modul) lewat form di sidebar: klien baru dengan warna, kode tiket otomatis, tanggal, repo GitHub, tim dan alokasi.
- Sub project punya backlog, Gantt, dan simulasi sendiri. Angkanya digabung ke project induk (badge sidebar dan kartu "Fase / modul" di Board).
- Klien dan project buatan sendiri tersimpan permanen di database tracker (koleksi `workspace`).
- Project kosong aman di semua halaman (Board, Tabel, Kalender, Timeline, QA, Simulasi, Dashboard).

## v0.7.2 (10 Des 2026)
- Mode terang didesain ulang secara profesional: palet Slate + Indigo. Aksen indigo hanya untuk aksi (tombol, menu aktif, progres), kartu putih bersih, latar abu kebiruan, garis tipis.
- Kartu tugas memakai tint pastel tipis dengan garis warna di kiri sesuai jenis pekerjaan (bukan blok warna penuh).
- Kartu ringkasan portfolio diganti kartu putih dengan progres keseluruhan, tanpa ruang kosong.
- Spasi memakai kelipatan 8px, huruf sumbu grafik lebih besar, label bulan Timeline tidak lagi bertumpuk.
- Semua kombinasi teks dan latar memenuhi kontras WCAG AA. Warna grafik lolos uji buta warna.


## v0.7.3 (10 Des 2026)
- Tab baru **Anggaran** per project dan menu global **Anggaran** (ringkasan portofolio per klien dan sub project).
- Biaya dihitung dari tarif harian per peran x alokasi x hari kerja + overhead harian. Ada anggaran disetujui (BAC + cadangan), biaya aktual, EAC, ETC, VAC, SPI, CPI, TCPI.
- Lima fase PMI (Initiating, Planning, Executing, Monitoring & Controlling, Closing) dengan checklist deliverable dan anggaran per fase.
- Dampak delay: biaya tim tertahan, overhead harian, penalti SLA (dengan batas), pemakaian cadangan, P50 dan P80.
- Skenario what-if (9 pilihan) dan rekomendasi PMO otomatis.
- Mandays per peran dan per anggota; halaman Members menampilkan perkiraan mandays per minggu.
- Asumsi (tarif, overhead, penalti, cadangan) bisa diubah dan tersimpan untuk project buatan sendiri.

## v0.7.4 (10 Des 2026)
- Halaman Members: tambah, ubah (nama, peran, warna), dan hapus anggota. Anggota dengan tugas terbuka tidak bisa dihapus.
- Panel detail per orang: project yang bergantung padanya, alokasi yang bisa diubah langsung, tugas rekan yang menunggu, penanda satu-satunya peran di project, lepas atau tambah ke project.
- Indikator beban kerja per orang (Ringan, Pas, Padat, Overload) dari alokasi, tugas terbuka, dan keterlambatan, dengan ambang per peran yang bisa diubah.
- Tombol Ubah project: nama, kode, repo, tanggal, tim dan alokasi. Komposisi simulasi dan anggaran ikut diperbarui.

## v0.7.5 (11 Des 2026)
- Tab Anggaran dibagi tiga: Rancangan, Pemantauan (EVM), Realisasi.
- Rancangan 7 langkah: jadwal awal dan akhir tiap fase PMI, biaya tim dari gaji per peran (beban % dan hari kerja per bulan), overhead, cadangan risiko, biaya non-tim, anggaran per fase (otomatis atau manual), nilai kontrak dan profit dua arah (target margin ke harga minimum, atau kontrak ke margin), PPN dan PPh 23, lampu deadline dan batas delay sebelum margin turun atau rugi, termin pembayaran dan arus kas bulanan.
- Tarif harian khusus per orang (opsional) di form anggota.
- Realisasi biaya: bila ada catatan, AC dan CPI memakai angka nyata.
- Menu Anggaran global: tabel gaji per peran, kolom kontrak dan margin, KPI profit proyeksi.
- Perbaikan: error replaceState di konsol saat pindah halaman.

## v0.7.6 (11 Des 2026)
- Mode titik awal anggaran per project: Mulai dari harga (PPMP) atau Mulai dari biaya. Bisa dipilih di form project dan di tab Anggaran.
- PPMP: nilai kontrak dibagi % per pos (tim 55, overhead 8, non-tim 7, cadangan 5, profit 25), per fase PMI (5/15/55/10/15), dan per peran (proporsional komposisi tim x tarif, bisa manual).
- Pembanding pagu vs rencana biaya per pos, fase, dan peran; mandays dan jumlah orang maksimal per peran; tanggal selesai maksimal sebelum pagu habis.
- Tombol Jadikan PPMP baseline anggaran. Peringatan di Perlu perhatian saat realisasi pos/fase lewat 80% pagu.

## v0.7.7 (11 Des 2026)
- Tombol + di judul KLIEN & PROJECT dengan menu: Klien baru (nama, warna), Project baru, Sub project (induk otomatis dari project yang sedang dibuka).
