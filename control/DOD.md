# Kriteria selesai (Definition of Done)

Nilai tahap yang sedang dikerjakan pada [blueprint](BLUEPRINT.md).
Tutup unit ketika semua syarat yang relevan terbukti. Jika ada syarat
yang belum dapat diuji, catat bagian yang tertahan dan pemeriksaan berikutnya.
Sebutkan alasan jika sebuah syarat memang tidak berlaku.

## 1. Peta sumber

- Identitas sumber, revisi atau hash, lokasi asli, dan status pemasangan
  diketahui atau ditandai belum diketahui dengan alasan.
- Untuk setiap direktori, tunjukkan instruksi inti, referensi yang dibaca,
  dependensi yang dipanggil, serta lokasi lisensi dan atribusi tambahan.
- Bedakan salinan identik, varian dan runtime. Catat keputusan awal per
  komponen beserta alasan untuk mempertahankan, menggabungkan, menulis ulang
  atau mengecualikannya.

## 2. Kurasi

- Satu contoh penggunaan memiliki input, hasil yang diharapkan dan batas
  perubahan. Tunjukkan aturan yang bertentangan dan keputusan penyelesaiannya.
- Setiap bagian yang dipilih dapat ditelusuri ke sumbernya. Periksa
  [izin dan atribusi](../licenses/README.md) sebelum memasukkan materi.
  Tandai secara spesifik bagian yang masih tertahan.

## 3. Ekstraksi dan pengujian

- Instruksi hasil kurasi dapat dibaca dari lokasi tujuan. Seluruh referensi
  yang diperlukan bisa ditemukan. Kredit dan keterangan perubahan ikut terbawa.
- Bandingkan perilaku sebelum dan sesudah pada input yang sama. Buktikan
  perilaku penting tetap berfungsi atau catat perubahan yang disetujui.
- Untuk mesin yang ditulis ulang, jalankan jalur pemakaian normal, kasus
  batas dan kegagalan relevan. Catat dependensi runtime yang tersisa.

## 4. Integrasi

- Untuk setiap aplikasi dalam lingkup, pastikan sesi baru menemukan dan
  menggunakan skill dari sumber yang benar pada permintaan biasa.
- Periksa hasil yang dialami pengguna dan satu tugas di luar cakupan skill.
  Jika targetnya portabilitas, ulangi dari clone bersih dan dokumentasikan
  prasyarat eksternal yang diperlukan.

## Bukti penutup

Di [titik lanjut](../work/CURRENT_STATE.md), sebutkan hasil, lokasi bukti
atau cara mengulangnya, keterbatasan dan tindakan berikutnya. Kaitkan
klaim dengan tahap yang diuji. Contohnya, tautan valid membuktikan struktur
file. Untuk membuktikan aktivasi, cek sesi aplikasi dan hasil tugasnya.

Untuk perubahan panduan kerja, cek tautan dan konsistensi instruksi.
Jika aturan pemulihan berubah, simulasikan interupsi di salinan terpisah.
Pastikan hasil parsial terdeteksi, versi lama bisa ditelusuri melalui Git,
dan clone baru menjelaskan langkah berikutnya tanpa log privat.
