# Memilih alat dan model

Tentukan kebutuhan kapabilitas, risiko salah, dan bukti yang dibutuhkan lebih
dulu. Nama model di bawah hanyalah kandidat implementasi yang dapat diganti
kapan saja tanpa mengubah kriteria selesai di [DOD](DOD.md). Pemulihan dan
verifikasi inti tidak boleh bergantung pada vendor tertentu, CodeGraph, riwayat
chat, maupun memori proprietari.

## Routing berbasis kapabilitas

| Kebutuhan tugas | Kapabilitas minimum & biaya | Kandidat contoh (dapat diganti) | Pemeriksaan wajib |
| --- | --- | --- | --- |
| Temukan file, hitung hash, bandingkan versi, cek tautan | Alat deterministik lokal (biaya token nol) | `rg`, Git, `sha256sum`, Python/shell | Cocokkan jalur, revisi, dan hash. Bedakan salinan identik, varian, dan cache. |
| Telusuri pemanggil fungsi atau dependensi kode | Pencarian langsung pada source; indeks kode bersifat opsional | `rg` + baca source (atau CodeGraph hanya jika indeks cocok dengan `HEAD`) | Periksa langsung definisi dan pemanggil yang menentukan hasil. |
| Kelompokkan entri, rangkum instruksi eksplisit, audit struktur | Model cepat-menengah, penalaran rendah–sedang | Kandidat lintas vendor tier cepat/menengah (mis. Neon/Sol) | Tunjukkan bagian sumber dan revisi untuk setiap hasil. |
| Petakan dependensi rumit, ekstrak skill kompleks, uji kasus batas | Model analisis/kode kuat, penalaran sedang–tinggi | Kandidat lintas vendor tier analisis kuat (diuji di pilot) | Periksa referensi transitif, input kosong, kasus gagal, dan perbandingan sebelum/sesudah. |
| Selesaikan konflik lintas skill atau tinjau perubahan berisiko | Model penalaran tertinggi atau review independen lintas vendor, penalaran tinggi | Kandidat tier penalaran tertinggi lintas vendor (mis. Astra/Opus/Neon) | Uji keputusan terhadap brief, batas tugas, dan contoh yang sama. |

## Biaya, eskalasi, de-eskalasi, dan fallback aman

- **Pemilihan sadar biaya (*cost-aware*):** selalu dahulukan alat deterministik
  sebelum LLM, dan mulai dari tingkat penalaran terendah yang realistis untuk
  risiko tugasnya.
- **Uji contoh kecil sebelum massal:** sebelum memproses banyak sumber, uji
  satu contoh kecil yang mencakup instruksi biasa, dependensi executable, dan
  konflik aturan. Bandingkan kelengkapan hasil, cacat nyata, serta waktu dan
  penggunaan bila tercatat oleh CLI atau pemilik. Simpan catatan hasil pilot di
  `inventory/`.
- **Eskalasi penalaran:** naikkan tingkat penalaran atau kelas model bila ada
  konflik yang belum terpecahkan, referensi transitif terlewat, atau uji gagal.
- **De-eskalasi penalaran:** bila pilot menunjukkan tingkat penalaran atau tier
  lebih rendah lulus tanpa cacat material, gunakan tier tersebut sebagai
  baseline untuk unit sejenis agar kuota dan biaya tetap hemat.
- **Kriteria selesai independen model:** setiap model—kuat maupun ringan—dinilai
  dengan bukti dan syarat selesai yang sama di [DOD](DOD.md). Tidak ada vendor
  yang diasumsikan unggul tanpa bukti hasil.
- **Kontinuitas lintas vendor & kuota habis:** jika kuota habis di tengah
  tugas, lanjutkan dari [titik lanjut](../work/CURRENT_STATE.md), checkout Git,
  dan catatan [inventory/](../inventory/README.md) menggunakan model atau CLI
  lain yang tersedia tanpa meminta pemilik merekonstruksi percakapan.
- **Fallback aman saat hanya tersedia model lebih lemah:** lanjutkan hanya
  bagian deterministik atau mekanis yang dapat diverifikasi langsung. Untuk
  keputusan konflik berisiko atau review kritis, bila model fallback gagal
  verifikasi atau masih menghadapi ambiguitas, tandai unit sebagai `TERHAMBAT`
  atau `MENUNGGU ARAHAN` daripada memaksakan keputusan berkeyakinan rendah.
