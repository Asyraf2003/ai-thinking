# Peta sumber Unslop

## Identitas dan instalasi

- Entri `upstream.unslop` di [sources.toml](sources.toml), dengan unit tepat
  `skills/unslop` pada [commit upstream](https://github.com/heydamir/unslop/commit/896748a3220f50b16070b065941d9abba9e9b4f3).
- `verified_revision` = `896748a3220f50b16070b065941d9abba9e9b4f3`.
  ID tree Git `skills/unslop` = `caa4a8f64b538616a2e1cf37505f419195efc27e`.
- `content_hash` (SHA-256 manifes direktori) =
  `2604c61f351afeb0b737e95b0e9749438a8f9ae7fc5c58822df75fe97e259233`.
  Manifes berisi satu baris `SHA-256␠␠jalur\n` per file, urut byte menurut
  jalur relatif dari root upstream.
- Status pemasangan di mesin pilot: `terpasang`. Symlink
  `~/.agents/skills/unslop` dan `~/.claude/skills/unslop` menunjuk ke direktori
  yang sama di checkout upstream pada `~/.local/share/unslop/skills/unslop`.
  Seluruh 17 file identik byte demi byte dengan blob pin. Himpunan jalur juga
  cocok. Tidak ada varian atau berkas tambahan dalam direktori yang diperiksa.
  Dua symlink itu mewakili satu salinan, tanpa bukti dua aktivasi runtime.
  Cache dan jalur penemuan lain di luar pemeriksaan. Checkout AI Thinking masih
  mencatat sumber sebagai kandidat tanpa salinan kurasi di `skills/unslop`.

## Komponen, dependensi, dan keputusan awal

Semua jalur pada tabel relatif terhadap `skills/unslop`. Keputusan di bawah
adalah usulan pemetaan Tahap 1 untuk dipertimbangkan jika kurasi kemudian
diizinkan.

| Komponen | Peran dan keterkaitan | Keputusan awal dan alasan |
| --- | --- | --- |
| `SKILL.md` | Instruksi inti dari melihat layar, audit dan arah desain, sembilan lintasan perbaikan, pemeriksaan, sampai laporan. Membaca referensi di bawah dan menawarkan snapshot atau video bila kasus memerlukan. | Pertahankan sebagai sumber instruksi inti. Alur pemeriksaan dan batas tiap mode perlu tetap bisa ditelusuri. |
| `references/signs.md`, `references/tokens.md` | Daftar sinyal untuk audit dan nilai desain untuk implementasi. Keduanya merujuk panduan skrip bahasa yang relevan. | Pertahankan sebagai pasangan audit dan penerapan. |
| `references/rtl.md`, `references/cjk.md` | Aturan yang dibaca untuk layar kanan-ke-kiri atau beraksara Tionghoa, Jepang, dan Korea. SKILL.md memberi aturan bahasa prioritas pada konteks tersebut. | Pertahankan sebagai referensi bersyarat. |
| `references/visuals.md`, `references/effects.md`, `references/refs.md` | Pemilihan visual, teknik efek, dan contoh sebelum lintasan visual. `visuals.md` merujuk `effects.md`. Contoh efek glyph menggunakan Canvas bila dipilih. `refs.md` menautkan lima WebP dan menyebut contoh dashboard di root upstream. | Pertahankan catatan sebagai referensi. Pisahkan keputusan pemakaian aset contoh dari naskah. |
| `references/refs/{unslop-hero-after,unslop-dashboard-after,beacon-engraving,meadow-3d,story-dashboard-frames}.webp` | Lima contoh yang ditautkan `refs.md`. `SKILL.md` juga merujuk langsung ke rangkaian frame untuk story. | Kecualikan dari paket inti yang diusulkan. Pertahankan penunjuk ke asal sebagai bahan telaah dan tahan pemakaian ulang aset sesuai catatan lisensi. |
| `agents/openai.yaml` | Nama tampilan, deskripsi pendek, dan prompt awal antarmuka. Tidak diimpor skrip. | Pertahankan sebagai kandidat metadata bila aplikasi tujuan mendukungnya. |
| `scripts/snapshot.mjs` | Cabang snapshot menerima URL atau file lokal dan menghasilkan HTML serta tangkapan PNG. Memerlukan Node.js, salah satu dari `playwright` atau `playwright-core`, serta Chromium/Chrome. Modul dicari lewat jalur skrip lalu proyek pemanggil. Browser dapat berasal dari `CHROME_PATH`, lokasi sistem yang dideteksi, atau instalasi Playwright. Halaman dan sebagian sumber daya dapat memerlukan akses jaringan. | Pertahankan sebagai pembantu opsional untuk kasus snapshot. |
| `scripts/story.mjs` | Cabang video memakai HTML story, Node.js, Playwright/Core dan Chromium/Chrome melalui jalur yang sama. Menjalankan server loopback untuk melayani input dan aset melalui `story-path.mjs`. Ekspor MP4 menambah FFmpeg dengan encoder `libx264` dan membuat frame sementara. Pratinjau `--play` memakai browser berjendela tanpa FFmpeg. | Pertahankan sebagai pembantu opsional untuk permintaan story. |
| `scripts/story-path.mjs` | Diimpor langsung oleh `story.mjs`; menangani resolusi jalur dan tipe konten dengan modul bawaan Node.js. | Pertahankan bersama bantuan story karena merupakan dependensi langsungnya. |

Alur instruksi Markdown dapat dibaca tanpa memasang paket skrip. Browser
menambah kemampuan verifikasi visual bila tersedia. Generator gambar atau
MCP hanya dipakai jika dibutuhkan Visuals dan tersedia. Font, aset input,
browser aplikasi, dan stack proyek mengikuti pekerjaan yang memakai skill.
Tidak ada manifest paket di direktori pilot. Metadata plugin dan halaman
contoh di root upstream berada di luar unit ini.

## Provenance dan lisensi

- Pencipta asal: **Damir Sokolovsky** (`@heydamir`). Pin memuat
  [LICENSE CC BY 4.0](https://github.com/heydamir/unslop/blob/896748a3220f50b16070b065941d9abba9e9b4f3/LICENSE),
  [CITATION.cff](https://github.com/heydamir/unslop/blob/896748a3220f50b16070b065941d9abba9e9b4f3/CITATION.cff)
  dan [pemberitahuan README](https://github.com/heydamir/unslop/blob/896748a3220f50b16070b065941d9abba9e9b4f3/README.md#license).
  Kredit pencipta juga tercantum pada
  [SKILL.md](https://github.com/heydamir/unslop/blob/896748a3220f50b16070b065941d9abba9e9b4f3/skills/unslop/SKILL.md)
  dan ketujuh referensi Markdown. Ketentuan atribusi ada di bagian 3 LICENSE.
- Tiga skrip dan YAML tidak memiliki notice lisensi tersendiri yang ditemukan.
  Dasar atribusi yang tercatat untuk komponen tersebut adalah LICENSE root
  dan pemberitahuan repositori pada pin. Instruksi story juga meminta kredit
  pada output video.
- **Tertahan untuk pemakaian ulang** — lima WebP di `references/refs/`.
  `references/refs.md` memberi kredit kolektif pada contoh, tetapi pin tidak
  memberi riwayat bahan atau izin per aset yang dapat diperiksa bagi unsur
  pihak ketiga yang mungkin termuat. Klarifikasi yang tertunda adalah asal
  tiap unsur yang hendak dipakai ulang. Lisensi dan hak akses materi dari
  situs input snapshot atau HTML story harus ditentukan pada kasus penggunaan
  masing-masing. Pilot ini menyimpan referensi dan temuan, tanpa mengimpor
  materi sumber. Ikuti [aturan atribusi koleksi](../licenses/README.md) jika
  adaptasi kemudian diizinkan.

## Bukti dan cara verifikasi ulang

Hasil inspeksi statis pada mesin pilot: objek commit dihitung ulang dan
`git fsck --strict --no-reflogs --no-dangling` bersih. Semua **17/17** file
cocok dengan pin, terdiri dari 8 Markdown, 3 MJS, 5 WebP, dan 1 YAML. Ketiga
file root `LICENSE`, `CITATION.cff`, dan `README.md` juga cocok.
**21/21** tautan Markdown relatif antarberkas dalam unit memiliki target.
Ketiga MJS lulus `node --check`. Tidak ada skrip, browser, atau integrasi
skill yang dijalankan. Commit, entri skill, dan LICENSE dilihat di sumber
publik. Fetch langsung dari shell terhenti pada resolusi DNS sehingga
pemeriksaan byte menggunakan objek Git terpasang yang cocok dengan pin publik.

Dari root AI Thinking, tetapkan `source_repo` ke checkout lokal upstream
atau checkout terpisah dari URL inventaris yang memiliki objek pin. Pada
mesin lain, cek pemasangan hanya bila jalur itu tersedia. Verifikasi struktur
dan hash publik tetap bisa dilakukan tanpa instalasi lokal. Jalankan:

```sh
(
  set -euo pipefail
  : "${source_repo:=$HOME/.local/share/unslop}"
  revision=$(python3 -c 'import tomllib; print(tomllib.load(open("inventory/sources.toml", "rb"))["upstream"]["unslop"]["revision"])')
  git -C "$source_repo" fsck --strict --no-reflogs --no-dangling "$revision"
  git -C "$source_repo" rev-parse "$revision:skills/unslop"
  git -C "$source_repo" ls-tree -r --name-only "$revision" -- skills/unslop |
    LC_ALL=C sort |
    while IFS= read -r path; do
      digest=$(git -C "$source_repo" cat-file blob "$revision:$path" | sha256sum)
      printf '%s  %s\n' "${digest%% *}" "$path"
    done | sha256sum
)
```

Untuk pemasangan, cocokkan target symlink yang ada dengan `realpath`,
bandingkan daftar file pada target dengan `git ls-tree -r --name-only` dan
bandingkan byte file dengan `git cat-file blob "$revision:$path"` dari
checkout upstream. Periksa kembali pin atau hash bila keduanya berubah.

**DoD Tahap 1 — 4/4.** Identitas dan pemasangan tercatat. Peta komponen,
dependensi, referensi dan notice lengkap untuk direktori pilot. Status
salinan serta keputusan awal tercatat. Bukti, provenance dan penahanan
pemakaian ulang tersimpan di inventaris ini.
