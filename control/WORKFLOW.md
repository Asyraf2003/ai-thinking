# Alur kerja lintas AI

Gunakan satu [titik lanjut](../work/CURRENT_STATE.md) untuk seluruh koleksi.
AI yang sedang mengerjakan tugas memperbaruinya selama bekerja, tanpa menunggu
permintaan rangkuman atau peringatan kuota. Untuk diskusi dan audit baca-saja,
cukup baca catatan dan laporkan temuan tanpa mengubah file apa pun.

## Ambil alih

1. Baca [tujuan](BLUEPRINT.md), batas tugas terbaru, dan status saat ini.
   Ikuti [pemulihan](../work/README.md) untuk mencocokkan checkout, seluruh
   commit parsial sejak checkpoint terakhir, status push, dan bukti lokal yang
   tersedia.
2. Jika status `AKTIF` atau working tree kotor, lakukan verifikasi kontekstual
   atas indikator sesi bersamaan (lock Git, worktree, stempel waktu, dan mtime
   file) sebelum menulis. Jangan mengasumsikan stempel waktu lama berarti sesi
   lain telah berhenti atau stempel waktu baru berarti sesi lain pasti masih
   berjalan.
3. Jika `work/CURRENT_STATE.md` sendiri terputus di tengah penulisan ulang,
   bandingkan `git diff -- work/CURRENT_STATE.md` dengan
   `git show HEAD:work/CURRENT_STATE.md` agar batas dan hambatan yang masih
   berlaku tidak hilang.
4. Pilih tindakan berdasarkan status berikut.

| Status | Tindakan |
| --- | --- |
| SIAP | Mulai langkah berikutnya dalam izin yang sudah diberikan. |
| AKTIF | Pastikan tidak ada sesi lain yang sedang menulis, periksa hasil parsial, lalu lanjutkan dari bagian pertama yang belum terbukti. |
| TERHAMBAT | Periksa apakah hambatan masih ada. Pertahankan pertanyaan yang perlu dijawab dan kerjakan bagian independen yang diizinkan. |
| MENUNGGU ARAHAN | Laporkan posisi terakhir. Lanjutkan tahap yang tertahan hanya setelah pemilik memberi arahan. |
| SELESAI | Tunjukkan bukti akhir bila diminta. Tunggu tugas baru. |

## Kerjakan satu unit

Satu unit menghasilkan sesuatu yang bisa diperiksa sendiri, misalnya peta
dependensi satu direktori. Tentukan [syarat selesai](DOD.md) untuk tahap itu.
Pilih [alat atau model](MODELS.md) berdasarkan kebutuhan kapabilitas dan
risiko salah. Pergantian model mengikuti bukti dan kriteria yang sama.

- **Saat memulai unit eksekusi** — sebelum analisis panjang atau edit pertama,
  setel `AKTIF` beserta waktu pembaruan terakhir sebagai indikator konteks.
  Tulis tahap, target, sumber atau revisi, batas, syarat selesai, dan tindakan
  berikutnya. Hanya satu sesi yang memperbarui catatan bersama pada satu waktu.
  Bila file berubah di luar sesi ini, baca ulang dan cocokkan dengan hasil
  aktual sebelum menyimpan.
- **Saat ada hasil penting** — simpan hasil permanen di file pemiliknya: peta
  teknis, revisi atau hash terverifikasi, dependensi, provenance, hambatan
  lisensi, dan bukti verifikasi di [inventory/](../inventory/README.md);
  deskripsi kemampuan bagi manusia di `desc/`; materi redistribusi di
  [licenses/](../licenses/README.md). Perbarui `work/CURRENT_STATE.md` segera
  setelah suatu pemeriksaan mengubah keputusan, termasuk saat gagal. Pecah unit
  panjang di batas yang bisa diuji.
- **Saat menutup unit** — periksa hasil terhadap kriteria tahap di
  [DOD](DOD.md). Beri status sesuai keadaan berikutnya. Jika ada unit lain yang
  sudah diizinkan, lanjutkan langsung. Jika terhambat, catat apa yang kurang,
  bagian yang ditahan, dan cara memastikannya.

## Ganti isi, simpan riwayat

Tulis ulang bagian yang berubah di `work/CURRENT_STATE.md`. Hapus rencana
kedaluwarsa dan pertahankan batas, bukti yang masih dibutuhkan, serta catatan
terbuka lintas unit sampai terbukti selesai atau dipindahkan ke file pemiliknya.
Simpan aturan stabil di `control/`, bukti teknis dan hambatan lisensi di
`inventory/`, serta penjelasan kemampuan di `desc/`.

Git menyimpan versi yang sudah di-commit. Pertahankan aturan **satu file logis
per commit** dan commit `work/CURRENT_STATE.md` **terakhir** setelah semua file
hasil unit selesai di-commit, sehingga checkpoint menutup rangkaian commit unit
tersebut. Pertahankan atribut co-author proyek yang berlaku. Sebelum beralih
perangkat, periksa diff, status branch terhadap remote, dan izin sebelum push.
Untuk melihat versi lama gunakan `git log -p -- work/CURRENT_STATE.md`.

Gunakan satu catatan berjalan ini. Hindari membuat laporan per model,
pergantian sesi, atau tanggal. Perubahan tanpa commit hanya ada di checkout
tersebut; commit lokal belum tersedia di PC lain sampai dibagikan ke remote.
