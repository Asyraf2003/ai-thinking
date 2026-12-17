# Peta 6 skill terpasang lainnya (belum ber-pin di sources.toml)

Dokumen ini melengkapi Tahap 1 untuk 6 direktori skill aktif lain yang
ditemukan di `~/.agents/skills/` (masing-masing juga memiliki symlink di
`~/.claude/skills/` yang menunjuk ke satu salinan fisik yang sama). Keenamnya
belum memiliki entri `repo`/`revision` terpin di [sources.toml](sources.toml)
dan belum memiliki clone Git upstream lokal di mesin ini.

## Ringkasan identitas, hash lokal, dan keputusan awal

Seluruh `content_hash` dihitung sebagai SHA-256 manifes `SHA-256␠␠jalur\n`
urut byte menurut jalur relatif `<nama-skill>/...` pada salinan terpasang di
`~/.agents/skills/<nama-skill>`.

| Skill | Berkas & komposisi | `content_hash` lokal | Metadata & lisensi lokal | Keputusan awal (untuk Tahap 2) |
| --- | --- | --- | --- | --- |
| `banner-design` | 2 berkas (2 `.md`) | `16c8555a0743e96598268e42b2ca7f4dc6a81ef2cb319ffaf80f95c71540a906` | `author: claudekit`, `v1.0.0`, frontmatter `license: MIT`; tidak ada file `LICENSE` | **Gabungkan / kecualikan** — tumpang tindih dengan `design` (yang sudah memuat banner design). |
| `brand` | 18 berkas (13 `.md`, 4 `.cjs`, 1 `.py`) | `73fd63678cf9ff62f3d1aac05b4d0109b093d79f000e677ff256674a7ef45dc0` | `author: claudekit`, `v1.0.0`; tidak ada file `LICENSE` | **Tinjau di Tahap 2** — evaluasi apakah perlu dipertahankan terpisah atau digabung ke `design`. |
| `design` | 41 berkas (19 `.md`, 14 `.py`, 8 `.csv`) | `109dec601dadf81ab3de33cf01338ee0f56d245638c77fc49ab2293a0b77226a` | `author: claudekit`, `v2.1.0`, frontmatter `license: MIT`; tidak ada file `LICENSE` | **Kurasi selektif** — dirujuk opsional di [UI.md](../UI.md); pisahkan panduan Markdown dari 14 skrip `.py` & integrasi API gambar eksternal. |
| `find-skills` | 1 berkas (1 `.md`) | `9a3e58811fb4c2cd9fdfa3fbaa4c2ab9e94e5ddbce43d28bbb1c0d845667c182` | Tidak ada metadata `author`/`license` maupun file `LICENSE` | **Tinjau / kecualikan** — utilitas pencarian skill umum, di luar domain UI inti. |
| `ui-styling` | 98 berkas (8 `.md`, 4 `.py`, 54 `.ttf`, 30 `.txt`, 1 `.json`, 1 tanpa ekstensi) | `08ff1dfd06a1e13311745711ca554afaec5aad2d4a9b44f35a4468352ccf10b2` | `author: claudekit`, `v1.0.0`, frontmatter `license: MIT`, ada `ui-styling/LICENSE.txt` | **Kurasi selektif — kecualikan 54 font `.ttf`** — dirujuk opsional di [UI.md](../UI.md); jangan impor 54 berkas font biner ke repo koleksi. |
| `ui-ux-pro-max` | 89 berkas (3 `.md`, 30 `.py`, 38 `.csv`, 15 `.json`, 3 `.pyc` cache) | `0f0f4e1b3ab2744c0f684eddbdc2f2c1eb237ecbce3dcd1e3c9b9add0ccae3dd` | Tidak ada file `LICENSE` root; ada `data/google-font-licenses.json` | **Kurasi selektif — buang 3 `.pyc` cache** — dirujuk opsional di [UI.md](../UI.md); evaluasi apakah data CSV/JSON & 30 `.py` benar-benar dibutuhkan atau cukup panduan inti. |

## Provenance, penahanan lisensi, dan bukti statis

- **Seluruh 6 skill di atas ditahan (*held*) dari impor ke `skills/`** sampai
  repo asal, revisi pin, dan teks lisensi lengkap (termasuk lisensi 54 berkas
  `.ttf` di `ui-styling` serta dataset CSV/JSON di `ui-ux-pro-max` dan
  `design`) dipastikan sesuai [aturan atribusi](../licenses/README.md).
- **Validasi statis lokal**: seluruh **49/49** berkas `.py` across 6 direktori
  (`brand` 1, `design` 14, `ui-styling` 4, `ui-ux-pro-max` 30) lulus
  pemeriksaan sintaks AST; tidak ada tautan Markdown relatif rusak yang
  ditemukan (`0` broken). Tidak ada skrip maupun aktivasi skill yang
  dijalankan.
- **Catatan cache**: ditemukan 3 berkas bytecode cache `.pyc` di dalam
  direktori terpasang `ui-ux-pro-max` — jangan pernah dihitung sebagai skill
  aktif atau di-commit ke repo.
- **Catatan model**: inspeksi statis lokal dilakukan oleh `Gemini 4 Neon`
  (penalaran `low`).

**DoD Tahap 1 — 2/4 (50%, parsial per sumber).** Kriteria 3 (status salinan,
cache `.pyc`, dan keputusan awal) serta kriteria 4 (peta & penahanan lisensi
tersimpan di `inventory/`) lulus. Kriteria 1 (identitas repo/pin upstream) dan
kriteria 2 (verifikasi berkas `LICENSE` upstream lengkap) masih tertahan
menunggu konfirmasi sumber upstream oleh pemilik atau sesi dengan jaringan.
