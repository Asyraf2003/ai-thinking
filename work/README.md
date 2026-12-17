# Berpindah sesi, model atau PC

[Titik lanjut](CURRENT_STATE.md) memuat satu pekerjaan aktif. Perbarui catatan
itu di tempat. Gunakan Git untuk melihat keadaan sebelumnya. Simpan alasan
keputusan permanen di [blueprint](../control/BLUEPRINT.md).

## Ketika mulai atau terputus

1. Baca [AGENTS.md](../AGENTS.md). Cocokkan unit aktif dengan branch, diff,
   perubahan yang sudah di-stage dan file baru. Periksa revisi input sebelum
   mempercayai hasil lama.
2. Di mesin yang sama, gunakan output CLI, laporan tes atau sesi asli yang
   sudah tersedia untuk memeriksa fakta yang kurang. Jika perlu, simpan penunjuk
   privat di `.local/session.md` berisi alat, lokasi, waktu, revisi dan bagian
   yang relevan. Contohnya, sesi Codex lokal dapat berada di
   `~/.codex/sessions/YYYY/MM/DD/`. Cocokkan direktori kerja dan tugas.
   Baca hanya bagian terkait dan jangan menyalin transkrip ke Git.
3. Di mesin lain, gunakan commit terakhir yang telah dibagikan, PR, dan
   ringkasan bukti. Bila data lokal hilang, ulangi hanya pemeriksaan yang
   menentukan langkah selanjutnya. Catat kekurangan yang tidak bisa
   direproduksi. Perubahan lokal yang belum dibagikan perlu dipulihkan
   dari mesin asal atau cadangannya.
4. Jika terputus di tengah edit, periksa hasil parsial sebelum melanjutkan.
   Jika terputus setelah push, cek status PR dan commit di remote sebelum
   menerbitkan ulang. Hasil yang belum diuji tetap berstatus belum teruji.

## Catatan minimum

Sebelum edit, tulis tujuan unit, sumber atau revisi, batas dan syarat selesai.
Setelah memeriksa satu unit, perbarui hasil, bukti yang bisa diulang,
pekerjaan tersisa dan satu langkah berikutnya. Sertakan hambatan bila ada.
Sebelum berganti PC, pastikan titik lanjut dan hasil terkait sudah tersedia
di remote sesuai izin publikasi.

Jangan masukkan identitas sesi, path pribadi, kredensial, data proyek privat
atau log mentah ke commit, issue maupun PR. Periksa diff yang akan dibagikan.
