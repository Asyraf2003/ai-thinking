# Asal dan atribusi

Mulai dari [peta sumber](../inventory/sources.toml) dan catat hasil pemeriksaan
lisensi serta provenance teknis di [inventory/](../inventory/README.md).
Periksa file lisensi pada revisi yang dipakai, termasuk pemberitahuan di dalam
modul. Kolom `license` di `sources.toml` hanya merangkum lisensi utama.

Saat mengimpor materi yang dapat dibagikan, simpan materi redistribusi (teks
lisensi, copyright, dan pemberitahuan terkait) di `licenses/<id-sumber>/`.
Pertahankan nama atau subfolder bila dua file memiliki nama yang sama.
Pertahankan juga kredit yang harus berada di file asal.

Simpan pemetaan provenance teknis (sumber, revisi terverifikasi, jalur asli,
perubahan, dan atribusi tiap bagian) di `inventory/`, lalu rujuk dari deskripsi
kemampuan di `desc/` atau file skill di `skills/`. Gunakan tautan relatif yang
berfungsi setelah clone. Jika skill diekspor sendiri, sertakan berkas yang
dirujuk.

Bila izin publikasi atau kompatibilitas belum jelas, tahan bagian tersebut dan
catat pembatasan serta pertanyaan terbukanya di `inventory/` agar tetap
bertahan melampaui pergantian [titik lanjut](../work/CURRENT_STATE.md). Periksa
lagi setiap kali revisi sumber berubah.
