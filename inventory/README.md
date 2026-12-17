# Aturan inventaris dan bukti tahan lama

Direktori `inventory/` memiliki kepemilikan atas data teknis yang harus
bertahan melampaui pergantian [titik lanjut](../work/CURRENT_STATE.md):
peta sumber, revisi atau hash terverifikasi, dependensi, provenance, pembatasan
lisensi yang belum tuntas, serta bukti verifikasi per tahap.

Deskripsi kemampuan untuk manusia tetap berada di `desc/`, sedangkan teks
lisensi dan pemberitahuan redistribusi saat impor disimpan di
[licenses/](../licenses/README.md).

## Struktur file

- `inventory/sources.toml` — indeks ringkas sumber lokal dan upstream beserta
  `repo`, `revision`, `paths`, `license`, `notices`, dan `status`.
- `inventory/<id-sumber>.md` (atau `inventory/<domain>.md`) — catatan teknis
  tahan lama untuk hasil Tahap 1–3 pada sumber atau domain terkait. Buat hanya
  saat unit pemetaan dimulai.

## Data wajib per unit terpetakan

Setiap catatan teknis di `inventory/` memuat minimal:

- **Identitas dan revisi terverifikasi** — `id` sumber sesuai `sources.toml`,
  `verified_revision` (commit upstream) dan/atau `content_hash` (SHA-256)
  salinan yang diperiksa, serta status pemasangan lokal (`terpasang`,
  `berbeda`, atau `belum diketahui` beserta alasannya).
- **Peta komponen** — instruksi inti, referensi yang dibaca, dependensi atau
  runtime yang dipanggil, serta pembedaan salinan identik, varian, dan cache.
- **Provenance dan keputusan** — keputusan per komponen (`pertahankan`,
  `gabungkan`, `tulis ulang`, atau `kecualikan`) beserta alasannya.
- **Status lisensi dan hambatan** — hasil pemeriksaan `LICENSE`/notice pada
  revisi tersebut dan daftar spesifik bagian yang masih **tertahan** (*held*)
  akibat pembatasan atau ketidakjelasan lisensi.
- **Bukti verifikasi** — perintah atau prosedur yang dapat diulang, ringkasan
  hasil (pisahkan simulasi vs runtime nyata), model/tingkat penalaran bila
  relevan, serta keterbatasan.

## Deteksi bukti usang (*stale evidence*)

Setiap kali `revision` di [sources.toml](sources.toml) diperbarui atau hash
salinan terpasang berubah, bandingkan dengan `verified_revision` /
`content_hash` pada catatan di `inventory/`. Jika tidak cocok:

1. Perlakukan bukti verifikasi dan pemeriksaan lisensi sebelumnya sebagai
   **usang (*stale*)**.
2. Jangan menutup Tahap 2–4 atau menerbitkan materi dari revisi baru sebelum
   perubahan dan lisensinya diperiksa ulang serta `verified_revision` diperbarui.
3. Pertahankan item lisensi yang masih tertahan di `inventory/` sampai
   pembatasannya benar-benar terselesaikan.
