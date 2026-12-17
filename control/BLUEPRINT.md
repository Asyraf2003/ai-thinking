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
- `inventory/sources.toml` memetakan sumber dan revisi. `desc/` menjelaskan
  kapan kemampuan dipakai dan bagaimana mengujinya.
- `skills/<nama>/SKILL.md` memuat instruksi operasional. Letakkan referensi
  yang dibaca sesuai kebutuhan di sampingnya. Simpan atribusi di `licenses/`.
- Ketika ada fungsi terukur yang perlu ditulis ulang, gunakan satu Cargo
  workspace dengan `crates/`. Pertahankan format data dan dependensi yang
  diperlukan. Uji kesetaraan sebelum mengganti implementasi.
- `control/` memuat keputusan lintas tugas. `work/` menunjukkan posisi kerja.
  Gunakan riwayat Git, issue dan PR untuk hasil yang sudah ditutup.

## Tahapan dan bukti selesai

1. **Peta sumber.** Temukan skill dengan alat lokal. Bedakan milik pengguna,
   bawaan aplikasi, plugin, proyek, dependensi dan cache. Bandingkan isi dan
   revisi sebelum menyatukan entri bernama sama. Catat MCP seperti CodeGraph
   sebagai runtime dengan fungsi tersendiri. Hasilnya daftar sumber yang bisa
   ditelusuri tanpa membawa data mesin ke repo publik.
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
