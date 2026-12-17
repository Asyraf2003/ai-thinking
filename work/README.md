# Memulihkan pekerjaan setelah interupsi

Baca [AGENTS.md](../AGENTS.md) dan [titik lanjut](CURRENT_STATE.md).
Gunakan [alur kerja](../control/WORKFLOW.md) untuk memilih tindakan sesuai
status dan [kriteria selesai](../control/DOD.md) untuk menilai hasil parsial.

## Periksa checkout

Jalankan dari root repo. Periksa juga file baru yang muncul di status.

```sh
git status -sb --untracked-files=all
git log -3 --oneline
git diff
git diff --cached
git log -1 -p -- work/CURRENT_STATE.md
```

Jika catatan tertinggal, periksa hasil edit dan revisi input. Pertahankan
pekerjaan pengguna. Ulangi hanya uji yang belum terbukti atau yang inputnya
berubah. Bila terputus sesudah push, periksa commit remote dan status PR
sebelum menerbitkan ulang.

## Cari bukti yang kurang

- **Di mesin asal**, buka output CLI, laporan uji atau sesi yang sudah ada.
  Cocokkan direktori kerja, revisi, waktu dan tugas. Jika diperlukan,
  `.local/session.md` bisa menyimpan petunjuk privat ke alat, lokasi, dan
  bagian data yang relevan. Contohnya, sesi Codex lokal dapat berada di
  `~/.codex/sessions/YYYY/MM/DD/`. Baca bagian yang menjawab pertanyaan saja.
- **Di perangkat lain**, cari branch kerja dan commit terakhir yang dibagikan.
  Gunakan bukti dalam repo dan PR. Jika hasil lokal hilang, ulangi pemeriksaan
  minimal yang aman atau pulihkan file dari mesin asal atau cadangannya.
  Pastikan operasi yang punya efek eksternal belum terjadi sebelum mencoba lagi.

Jangan masukkan identitas sesi, path pribadi, kredensial, data proyek privat
atau log mentah ke commit, issue maupun PR. Periksa diff yang akan dibagikan.

## Isi minimum titik lanjut

| Bagian | Yang dibutuhkan pengganti |
| --- | --- |
| Status dan unit | Satu status dari alur kerja, tahap, dan target saat ini |
| Acuan | Revisi input atau lokasi sumber dan hasil kerja |
| Batas | Lingkup izin, pekerjaan tertunda dan hambatan yang masih berlaku |
| Syarat selesai | Kriteria relevan yang dapat diperiksa |
| Bukti | Hasil terakhir yang bisa diulang dan bagian yang belum teruji |
| Berikutnya | Satu tindakan konkret atau keputusan yang ditunggu |

Gunakan format ini di satu file yang sama. Pertahankan bukti yang masih
dibutuhkan untuk melanjutkan, meskipun bagian lain telah diganti.
