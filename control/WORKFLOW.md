# Alur kerja lintas AI

Gunakan satu [titik lanjut](../work/CURRENT_STATE.md) untuk seluruh koleksi.
AI yang sedang mengerjakan tugas memperbaruinya selama bekerja, tanpa menunggu
permintaan rangkuman atau peringatan kuota. Untuk diskusi dan audit baca-saja,
cukup baca catatan dan laporkan temuan.

## Ambil alih

1. Baca [tujuan](BLUEPRINT.md), batas tugas terbaru dan status saat ini.
   Ikuti [pemulihan](../work/README.md) untuk mencocokkan Git, file kerja dan
   bukti CLI yang tersedia. Periksa apakah ada sesi lain yang masih menulis.
2. Pilih tindakan berdasarkan status berikut.

| Status | Tindakan |
| --- | --- |
| SIAP | Mulai langkah berikutnya dalam izin yang sudah diberikan. |
| AKTIF | Periksa hasil parsial dan lanjutkan dari bagian pertama yang belum terbukti. |
| TERHAMBAT | Periksa apakah hambatan masih ada. Simpan pertanyaan yang perlu dijawab dan kerjakan bagian independen yang diizinkan. |
| MENUNGGU ARAHAN | Laporkan posisi terakhir. Lanjutkan tahap yang tertahan hanya setelah pemilik memberi arahan. |
| SELESAI | Tunjukkan bukti akhir bila diminta. Tunggu tugas baru. |

## Kerjakan satu unit

Satu unit menghasilkan sesuatu yang bisa diperiksa sendiri, misalnya peta
dependensi satu direktori. Tentukan [syarat selesai](DOD.md) untuk tahap itu.
Pilih [alat atau model](MODELS.md) sesuai kesulitan. Pergantian model
mengikuti bukti dan kriteria yang sama.

- **Sebelum edit** — setel AKTIF. Tulis tahap, target, sumber atau revisi,
  batas, syarat selesai dan tindakan berikutnya. Hanya satu sesi yang
  memperbarui catatan bersama pada satu waktu. Bila file berubah, baca ulang dan
  cocokkan dengan hasil aktual sebelum menyimpan.
- **Saat ada hasil penting** — simpan hasil di file tujuannya. Perbarui
  bukti dan langkah berikutnya segera setelah suatu pemeriksaan mengubah
  keputusan, termasuk saat gagal. Pecah unit panjang di batas yang bisa diuji.
- **Saat menutup unit** — periksa hasil terhadap kriteria tahap. Beri status
  sesuai keadaan berikutnya. Jika ada unit lain yang sudah diizinkan, lanjutkan
  langsung. Jika terhambat, catat apa yang kurang dan cara memastikannya.

## Ganti isi, simpan riwayat

Tulis ulang bagian yang berubah. Hapus rencana kedaluwarsa dan pertahankan
batas, bukti serta hambatan yang masih berlaku. Simpan keputusan permanen
dan alasannya di blueprint. Peta lengkap tetap di inventaris.

Git menyimpan versi yang sudah di-commit. Ketika membuat commit, sertakan
titik lanjut yang sesuai dengan hasil unit sebelum beralih. Ikuti aturan
commit proyek. Jika perubahan dipisah per file, commit titik lanjut terakhir.
Periksa diff dan izin sebelum push. Untuk melihat versi lama gunakan
`git log -p -- work/CURRENT_STATE.md`.

Gunakan satu catatan berjalan ini. Hindari membuat laporan per model,
pergantian sesi atau tanggal. Perubahan tanpa commit hanya ada di checkout
tersebut. PC lain dapat melanjutkan dari revisi yang telah dibagikan.
