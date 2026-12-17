# Titik lanjut

**Tahap berikutnya — inventaris.** Mulai saat pemilik meminta melanjutkan
kurasi. Rujukan awal ada di [issue #1](https://github.com/Asyraf2003/ai-thinking/issues/1).

## Yang sudah diketahui

- [Peta awal](../inventory/sources.toml) mencatat dua entri di repo.
  `objective-evaluation` memiliki instruksi. `workflow` berisi `hello world`
  pada revisi `8399e2e`. Abaikan sebagai skill operasional sampai ada isinya.
- Tiga sumber untuk [alur UI](../desc/ui.md) telah dipetakan ke revisi dan
  lokasi file. Cocokkan direktori dari inventaris dengan revisi sumber
  untuk mengulang pemeriksaan. Materi ketiganya masih berada di luar repo.
- [Aturan UI](../UI.md) mengacu pada instalasi bersama. Aktivasi gabungan
  dan pemulihan runtime di PC lain masih perlu diuji.

## Unit pertama

Mulai dari sembilan direktori skill UI yang tercantum dalam `upstream`.
Pada mesin yang memiliki instalasi, bandingkan isi dan referensi dengan
revisi di inventaris. Jika hanya ada clone repo ini, gunakan sumber publik
pada revisi yang dicatat dan tandai keadaan instalasi sebagai belum diketahui.

**Selesai bila** setiap direktori memiliki daftar instruksi inti, dependensi
yang benar-benar dipanggil, atribusi terkait, dan keputusan awal untuk
mempertahankan, menggabungkan, menulis ulang atau mengecualikan komponennya.
Catat bukti dan sisa pekerjaan setelah tiap direktori. Untuk unit ini,
batasi perubahan pada pemetaan. Tunda penyalinan kode, penggantian skill live
dan publikasi sampai ada izin yang sesuai.

Setelah contoh UI tervalidasi, perluas inventaris sesuai
[blueprint](../control/BLUEPRINT.md). Jangan gunakan jumlah berkas di cache
sebagai jumlah skill yang aktif.
