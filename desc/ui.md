# Antarmuka

Gunakan [aturan UI](../UI.md) untuk membuat, memperbaiki atau meninjau layar.
Ketiga sumber berikut masih dipakai dari instalasi masing-masing. Revisi dan
jalur sumber ada di [inventaris](../inventory/sources.toml).

| Sumber | Kapan dipakai | Yang perlu diperiksa saat kurasi |
| --- | --- | --- |
| Impeccable | Menentukan alur, aksi utama dan arah visual | Bedakan panduan Markdown dari fungsi launcher dan engine. |
| Unslop | Menata jarak, hierarki, tipografi dan gerak | Periksa referensi visual serta kapan pengambilan snapshot memerlukan browser. |
| Anti-slop | Memeriksa teks, aksesibilitas dan kontrol yang terasa palsu | Pilih modul sesuai kasus. Telusuri pemeriksa kontras dan aturan mode kerja. |

## Contoh untuk membandingkan hasil

Minta AI merapikan form pencarian pada layar sempit sambil mempertahankan
gradien merek dan perilaku pencarian. Sertakan data uji dengan hasil cocok
dan hasil kosong. Periksa apakah input bisa dipakai lewat keyboard, hasil
benar-benar berubah, fokus terlihat, dan konten tidak terpotong di layar kecil.
Buka juga ukuran desktop. Catat perbedaan yang terlihat dan uji yang belum bisa
dijalankan. Contoh ini menjadi acuan saat mencoba gabungan skill.
