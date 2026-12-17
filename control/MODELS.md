# Memilih alat dan model

Pilih berdasarkan risiko salah dan bukti yang dibutuhkan. Nama model di sini
adalah kandidat awal untuk diuji. Pengganti dapat menggunakan model lain
dengan kemampuan setara.

| Pekerjaan | Pilihan awal | Pemeriksaan |
| --- | --- | --- |
| Temukan file, hitung hash, bandingkan versi | `rg`, Git, alat lokal | Cocokkan jalur dan revisi. Bedakan salinan identik dan varian. |
| Telusuri pemanggil fungsi atau dependensi kode | CodeGraph jika indeks sesuai checkout, atau `rg` dan source | Periksa langsung definisi dan pemanggil yang menentukan hasil. |
| Kelompokkan entri dan ambil instruksi eksplisit | Neon atau Sol, rendah hingga sedang | Tunjukkan bagian sumber untuk setiap hasil. |
| Petakan dependensi dan ekstrak satu skill kompleks | Sol 6.2, tinggi | Periksa referensi transitif, input kosong dan satu kasus gagal. |
| Selesaikan konflik lintas skill atau tinjau perubahan berisiko | Astra atau Opus, tinggi | Uji keputusan terhadap brief, batas tugas dan contoh yang sama. |

Sebelum memproses banyak sumber, coba contoh kecil yang mencakup instruksi
sederhana, dependensi executable dan aturan yang bertentangan. Bandingkan
kelengkapan hasil, kesalahan, waktu dan penggunaan yang benar-benar tercatat.
Naikkan tingkat penalaran bila ada konflik yang belum terpecahkan atau uji
gagal. Jika kuota habis, lanjutkan dari [titik kerja](../work/CURRENT_STATE.md)
dengan model yang tersedia. Gunakan syarat selesai yang sama.
