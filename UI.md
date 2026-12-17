---
trigger: always_on
---

# Pekerjaan antarmuka

Gunakan alur ini otomatis saat membuat, mengubah, mendesain ulang, atau menyempurnakan UI. Untuk audit atau diskusi, hormati batas baca-saja. Tugas tanpa perubahan antarmuka tidak memicu alur build. Semua skill dibaca melalui `~/.agents/skills/<nama>/SKILL.md`.

## Alur bersama

1. **Arah desain.** Muat Unslop, Impeccable, dan Antislop sebelum implementasi. Periksa brief, pengguna, tampilan awal, komponen, token, serta PRODUCT.md dan DESIGN.md bila ada. Gunakan panduan Impeccable yang sesuai dengan tugas. Pada UI baru atau perubahan alur besar, gunakan panduan `shape` untuk merumuskan hierarki, alur, aksi utama, dan karakter produk. Untuk perubahan kecil, ambil bagian yang relevan dan gunakan arah proyek yang sudah ada.
2. **Implementasi.** Gunakan Unslop dari awal untuk menjaga hierarki, ritme, tipografi, warna, teks, ikon, visual, dan gerak. Terapkan Antislop dalam mode tersimpan `during` sebagai filter saat build, dengan `antislop-ui` untuk UI dan skill turunan sesuai kebutuhan, seperti copywriting, aksesibilitas, atau mobile. Ambil hanya panduan yang relevan dari `ui-ux-pro-max`, `ui-styling`, atau `design` bila dibutuhkan.
3. **Prioritas.** Ikuti permintaan pengguna, batas tugas, dan sistem desain yang ada. Pertahankan merek, logo, konten, fungsi, aksesibilitas, serta gradien, glow, atau animasi yang sengaja dipilih. Perlakukan saran estetika skill sebagai masukan yang dinilai dalam konteks brief. Lanjutkan keputusan desain rutin tanpa persetujuan tambahan. Gunakan dokumentasi desain yang sudah ada atau brief yang eksplisit sebagai dasar. Buat artefak baru jika memang dibutuhkan oleh tugas.
4. **Pemeriksaan hasil.** Lakukan satu pemeriksaan bersama pada hasil render. Gunakan checklist Unslop dan Delivery Gate Antislop untuk menemukan pola generik, copy filler, kontrol semu, dan masalah visual. Ambil pemeriksaan Impeccable yang relevan untuk aksesibilitas, responsivitas, dan state interaksi. Periksa ukuran layar relevan, keterbacaan, kontras, fokus keyboard, overflow, gerak tereduksi, dan fungsi terdampak. Perbaiki temuan dalam lingkup tugas lalu cek ulang. Laporkan hasil pemeriksaan dan batas verifikasi yang benar-benar terjadi.
