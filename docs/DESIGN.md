# Panduan desain (token warna)

## Mode terang: Slate + Indigo
| Peran | Nilai | Catatan |
|---|---|---|
| Latar halaman | `#F4F5F9` | |
| Kartu / sidebar | `#FFFFFF` | |
| Latar sekunder (input, tile) | `#F1F3F8` | |
| Teks utama | `#12172B` | kontras 17.8:1 di atas putih |
| Teks sekunder | `#5B6478` | 5.9:1 |
| Garis | `#E4E7EE` | |
| Aksen (aksi) | `#4F46E5` | teks putih di atasnya 6.3:1 |
| Aksen lembut | `#EEF0FF` | menu aktif |
| Aman / Waspada / Risiko | `#0B7A3B` / `#A05A00` / `#B42318` | selalu dengan label, bukan warna saja |

Tint kartu tugas (garis kiri): Frontend amber `#F2A600`, Backend violet `#6A4CE2`, Mobile pink `#EE7FAC`, Data aqua `#00B894`, Security biru `#257DE0`.

Warna tahap SDLC di Gantt: Analisis `#9AA3B8`, UI/UX `#E0629F`, Development `#4F46E5`, Code review `#257DE0`, QA `#F2A600`, Bug fixing `#F47230`, UAT `#00A884`.

## Aturan
- Aksen indigo hanya untuk aksi dan progres, tidak untuk dekorasi.
- Status tidak pernah hanya warna: selalu ada label atau ikon.
- Spasi kelipatan 8px. Kartu: padding 22/24px, jarak antar kartu 20px.
- Warna grafik mengikuti urutan tetap: biru, jingga, aqua, kuning, magenta.
- Mode gelap memakai token sendiri (graphite + pastel), bukan hasil membalik mode terang.
