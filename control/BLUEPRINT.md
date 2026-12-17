# Tujuan koleksi

Pemilik dapat menyunting satu koleksi skill, menggunakannya di beberapa AI,
dan memulihkan hasil tuning dari GitHub setelah berganti PC. Pengganti yang
menerima checkout harus bisa menemukan tujuan, keputusan, bukti terakhir,
serta pekerjaan berikutnya tanpa mengetahui percakapan sebelumnya.

## Keputusan dasar

| Keputusan | Alasan |
| --- | --- |
| Simpan hasil kurasi yang boleh dibagikan di Git. Catat revisi asal. | Versi yang sudah dituning tetap tersedia ketika upstream berubah. |
| Tulis instruksi dalam Markdown. Gunakan Rust untuk mesin baru yang memerlukan eksekusi. | AI bisa membaca aturan lintas vendor. Pengukuran yang harus konsisten bisa diuji terpisah. |
| Pisahkan koleksi dari pemasangan. Aktifkan hanya skill relevan per proyek atau aplikasi. | Setiap CLI punya aturan penemuan skill dan dukungan symlink sendiri. |
| Simpan keputusan dan bukti ringkas di Git. Buka log mentah di lokasi asal. | Sesi bisa berakhir mendadak dan transkrip dapat berisi data privat. |

## Peta

- `PERSONALITY.md` mengatur cara kerja. `UI.md` mengatur kombinasi skill UI.
  Pertahankan lokasi keduanya karena bisa dirujuk langsung oleh aplikasi.
- `inventory/` menyimpan peta teknis sumber, revisi atau hash terverifikasi,
  dependensi, provenance, hambatan lisensi yang belum selesai, serta bukti
  verifikasi yang harus bertahan lintas checkpoint. Lihat
  [aturan inventaris](../inventory/README.md) dan
  [peta sumber](../inventory/sources.toml).
- `desc/` menjelaskan kemampuan secara ringkas bagi manusia: kapan dipakai,
  perilaku yang diharapkan, dan contoh perbandingan.
- `skills/<nama>/SKILL.md` memuat instruksi operasional. Letakkan referensi
  yang dibaca sesuai kebutuhan di sampingnya.
- `licenses/` menyimpan materi redistribusi (teks lisensi, copyright, dan
  pemberitahuan) saat mengimpor materi yang boleh dibagikan. Lihat
  [aturan atribusi](../licenses/README.md).
- Ketika ada fungsi terukur yang perlu ditulis ulang, gunakan satu Cargo
  workspace dengan `crates/`. Pertahankan format data dan dependensi yang
  diperlukan. Uji kesetaraan sebelum mengganti implementasi.
- `control/` memuat aturan operasional dan arsitektur yang stabil. `work/`
  memuat status berjalan (`CURRENT_STATE.md`) dan panduan pemulihan
  (`README.md`). Gunakan riwayat Git,
  [issue #1](https://github.com/Asyraf2003/ai-thinking/issues/1), dan PR untuk
  pelacakan serta hasil yang sudah ditutup.

## Tahapan dan bukti selesai

1. **Peta sumber.** Temukan skill dengan alat lokal. Bedakan milik pengguna,
   bawaan aplikasi, plugin, proyek, dependensi, dan cache — jangan gunakan
   jumlah berkas di cache sebagai jumlah skill aktif. Bandingkan isi dan revisi
   sebelum menyatukan entri bernama sama. Catat MCP seperti CodeGraph sebagai
   runtime opsional dengan fungsi tersendiri. Pada mesin yang hanya memiliki
   clone repo, periksa sumber publik pada revisi tercatat dan tandai status
   instalasi belum diketahui. Hasilnya tersimpan di `inventory/` tanpa membawa
   data mesin ke repo publik.
2. **Kurasi per kemampuan.** Mulai dari satu kasus nyata. Petakan bagian yang
   dipertahankan, digabung, ditulis ulang atau ditinggalkan beserta alasannya.
   Tinjau lisensi setiap bagian. Simpan contoh input, perilaku yang diharapkan
   dan konflik yang harus diselesaikan.
3. **Ekstraksi dan pengujian.** Ambil instruksi serta file pendukung yang
   dipakai. Bandingkan hasil dengan contoh yang sama sebelum dan sesudah
   tuning. Catat fungsi yang hilang atau masih bergantung pada upstream.
4. **Integrasi.** Setelah diizinkan, hubungkan koleksi ke aplikasi tujuan.
   Uji permintaan biasa dalam sesi baru, konfirmasi skill yang dibaca dan
   periksa hasilnya. Ulangi dari clone bersih untuk membuktikan portabilitas.

Publikasikan hanya materi yang sudah diperiksa. Jika satu sumber terhambat,
catat penghalangnya dan lanjutkan bagian independen dalam lingkup tugas.
