# Kriteria selesai (Definition of Done)

Nilai tahap yang sedang dikerjakan pada [blueprint](BLUEPRINT.md).
Tutup unit ketika semua syarat yang relevan terbukti dengan kriteria yang sama
apa pun model yang mengerjakannya. Jika ada syarat yang belum dapat diuji,
catat bagian yang tertahan dan pemeriksaan berikutnya. Sebutkan alasan jika
sebuah syarat memang tidak berlaku.

Untuk [progres unit](WORKFLOW.md#laporkan-progres), hitung setiap kriteria
wajib yang berlaku satu kali. Kriteria yang sebagian terpenuhi, terhambat,
gagal, belum diuji, atau didukung bukti usang tetap dalam pembagi dengan nilai
nol. Kriteria yang memang tidak berlaku boleh dikeluarkan dengan alasan
tercatat. Unit mencapai 100% dan masuk pembilang tahap setelah semua kriteria
wajib yang berlaku lulus terverifikasi. Jika daftar kriterianya belum
ditetapkan, laporkan bahwa progres unit belum dapat dihitung.

## 0. Persiapan kerangka

Untuk unit standar progres, periksa lima kriteria berikut.

1. Progres unit dapat dihitung ulang dari DoD dan bukti, dengan aturan jelas
   untuk kriteria yang belum lulus atau tidak berlaku.
2. Progres tahap hanya menghitung unit selesai dan menyebut lingkup yang
   disetujui sebagai pembagi.
3. Estimasi keseluruhan menyebut rumus, bobot sementara, dan perlakuan untuk
   lingkup yang belum diketahui.
4. Checkpoint memuat hitungan, lingkup, posisi, tindakan berikutnya, serta
   rujukan bukti di file pemilik. Bukti teknis per sumber tersimpan di
   [inventory/](../inventory/README.md).
5. Tautan, TOML, dan contoh hitungan serta konsistensinya dengan workflow
   diperiksa.

## 1. Peta sumber

- Identitas sumber, revisi atau hash konten, lokasi asli, dan status pemasangan
  diketahui; pada mesin clone-only tanpa instalasi lokal, periksa sumber publik
  pada revisi tercatat dan tandai status instalasi belum diketahui beserta
  alasannya.
- Untuk setiap direktori, tunjukkan instruksi inti, referensi yang dibaca,
  dependensi atau skrip yang dipanggil, serta lokasi lisensi dan atribusi
  tambahan.
- Bedakan salinan identik, varian, cache, dan runtime — jangan hitung berkas di
  cache sebagai skill aktif. Catat keputusan awal per komponen beserta alasan
  untuk mempertahankan, menggabungkan, menulis ulang, atau mengecualikannya.
- Simpan peta teknis, revisi atau hash terverifikasi, provenance, serta
  pembatasan lisensi yang belum terselesaikan di
  [inventory/](../inventory/README.md) agar bertahan melampaui pergantian
  checkpoint.

## 2. Kurasi

- Simpan deskripsi kemampuan, satu contoh penggunaan (input, hasil yang
  diharapkan, dan batas perubahan), serta penyelesaian aturan yang bertentangan
  di `desc/`.
- Setiap bagian yang dipilih dapat ditelusuri ke sumber dan revisinya di
  [inventory/](../inventory/README.md). Periksa
  [izin dan atribusi](../licenses/README.md) sebelum memasukkan materi.
  Pertahankan daftar spesifik bagian yang masih tertahan karena lisensi di
  `inventory/` sampai tuntas.
- Bila `revision` sumber di [sources.toml](../inventory/sources.toml) berubah,
  bukti verifikasi dari revisi sebelumnya dianggap usang (*stale*) dan wajib
  diperiksa ulang sebelum dipakai untuk keputusan kurasi atau ekstraksi.

## 3. Ekstraksi dan pengujian

- Instruksi hasil kurasi dapat dibaca dari lokasi tujuan (`skills/<nama>/`).
  Seluruh referensi yang diperlukan bisa ditemukan. Materi redistribusi, kredit,
  dan keterangan perubahan tersimpan sesuai [licenses/](../licenses/README.md).
- Bandingkan perilaku sebelum dan sesudah pada input yang sama dengan **model
  dan tingkat penalaran yang sebanding** (atau catat perbedaannya sebagai
  keterbatasan). Buktikan perilaku penting tetap berfungsi atau catat perubahan
  yang disetujui, lalu simpan bukti dan revisi input yang diuji di
  [inventory/](../inventory/README.md).
- Untuk mesin yang ditulis ulang, jalankan jalur pemakaian normal, kasus batas,
  dan kegagalan relevan. Catat dependensi runtime yang tersisa.

## 4. Integrasi

- Untuk setiap aplikasi dalam lingkup, buktikan sesi baru menemukan dan memuat
  skill dari **jalur dan versi yang benar** pada permintaan biasa. Verifikasi
  bahwa skill kurasi tidak tertutupi (*shadowed*), digandakan, atau digantikan
  oleh instalasi lama, konfigurasi global, maupun cache.
- Periksa hasil yang dialami pengguna dan satu tugas di luar cakupan skill
  untuk memastikan tidak terjadi aktivasi keliru. Jika targetnya portabilitas,
  ulangi dari clone bersih dan dokumentasikan prasyarat eksternal yang
  diperlukan.

## Bukti penutup

Di [titik lanjut](../work/CURRENT_STATE.md), sebutkan hasil, lokasi bukti
tahan lama (mis. file di `inventory/`) atau perintah untuk mengulangnya,
keterbatasan, dan tindakan berikutnya. Pisahkan secara eksplisit antara **hasil
simulasi** dan **verifikasi runtime nyata**.

Kaitkan klaim dengan tahap yang diuji: path yang terpetakan atau tautan valid
membuktikan struktur file, bukan fungsi atau aktivasi skill. Untuk membuktikan
aktivasi, periksa sesi aplikasi baru, jalur skill yang benar-benar dimuat, dan
hasil tugasnya.

Untuk perubahan kerangka kerja, periksa tautan, validitas TOML, dan konsistensi
instruksi. Jika aturan pemulihan berubah, simulasikan interupsi di salinan
terpisah (termasuk commit parsial, penulisan ulang state yang terpotong,
kebocoran direktori privat, deteksi bukti usang, dan clone bersih tanpa log
privat).
