# Peta sumber Impeccable

## Identitas dan instalasi

- Entri `upstream.impeccable` di [sources.toml](sources.toml), dengan unit
  `.agents/skills/impeccable` pada pin tercatat
  `e3f7ad851177ad61d699dfcb036a9337c5ba16f6` (`https://github.com/pbakaus/impeccable`).
- `verified_revision` = **belum diverifikasi terhadap pin upstream** (tidak ada
  clone Git lokal `pbakaus/impeccable` di mesin ini dan fetch jaringan/GitHub
  belum dijalankan). Salinan terpasang mencatat `SKILL.md`
  `metadata.version = 4.13.16` dan `scripts/VERSION = 0.1.51`.
- `content_hash` (SHA-256 manifes direktori terpasang, 68 berkas) =
  `28964d412178953bf1d7865784aedc69df11b7ed42f6ca897c2f5c39202f11a3`.
  Manifes berisi satu baris `SHA-256␠␠jalur\n` per berkas, urut byte menurut
  jalur relatif `.agents/skills/impeccable/...`.
- Status pemasangan di mesin ini: `terpasang` (kecocokan terhadap pin
  `e3f7ad85...` belum dikonfirmasi). `~/.agents/skills/impeccable` adalah
  direktori nyata tanpa `.git`, sedangkan `~/.claude/skills/impeccable` adalah
  symlink yang menunjuk ke `~/.agents/skills/impeccable`, sehingga keduanya
  mewakili **satu salinan fisik** (68 berkas: 50 `.md`, 5 `.toml`, 5 `.js`,
  3 `.json`, 1 `.yaml`, 1 `.cmd`, 1 `.txt`, 2 tanpa ekstensi yaitu `VERSION`
  dan launcher `impeccable`).
- Pemeriksaan lintas jalur penemuan, plugin, dan cache lokal (`~/.agents/`,
  `~/.claude/` termasuk `~/.claude/plugins/`, `~/.codex/skills/`,
  `~/.gemini/config/skills/`, `~/.gemini/config/plugins/`, `~/.config/`,
  `~/.local/share/`, `~/.cache/`) tidak menemukan salinan skill ganda maupun
  plugin Impeccable lain.
- **Runtime & cache terpisah di `~/.impeccable/`** (bukan skill aktif dan tidak
  boleh disalin ke repo): ditemukan direktori `~/.impeccable/bin/0.1.36`
  (binary engine versi lama `0.1.36`, **tidak cocok** dengan `scripts/VERSION`
  `0.1.51` pada salinan skill terpasang) beserta state runtime lokal
  (`account/`, `config.json`, `hook-claims/`, `hook-sessions/`,
  `update-check.json`). Binary `impeccable` tidak berada di `PATH`. Checkout
  AI Thinking masih mencatat sumber sebagai kandidat tanpa salinan kurasi di
  `skills/impeccable`.

## Komponen, dependensi, dan keputusan awal

Semua jalur pada tabel relatif terhadap `.agents/skills/impeccable`. Keputusan
di bawah adalah usulan pemetaan Tahap 1 — dengan pemisahan tegas antara
panduan Markdown dan fungsi launcher/engine sesuai [deskripsi UI](../desc/ui.md).

| Komponen | Peran dan keterkaitan | Keputusan awal dan alasan |
| --- | --- | --- |
| `SKILL.md` | Instruksi inti (`v4.13.16`): prinsip kerja, setup launcher (`scripts/impeccable context`) beserta fallback Markdown-only saat launcher tidak tersedia (baris 25), 4 mode permukaan (`Persuade`, `Operate`, `Read`, `Experience`), dan tabel routing 23 perintah. | Pertahankan sebagai sumber rujukan utama saat kurasi. Perlu adaptasi agar melepaskan ketergantungan wajib ke launcher biner dan selaras dengan [UI.md](../UI.md). |
| `reference/{shape,audit,audit.native,polish,craft-floor,critique,critique-rubric,harden,adapt,adapt.native,clarify,layout,typeset,colorize,animate,bolder,quieter,distill,delight,overdrive,onboard,optimize,init,document,extract,routing,new-work,new-work-world,new-work-comp,mode-operate,mode-persuade,mode-read,operate,component-review,region-map,visualize,ios,android,craft}.md` (39 berkas) | Playbook Markdown inti untuk perencanaan (`shape`, `new-work*`), audit/kritik (`audit`, `critique*`, `craft-floor`), penyempurnaan (`polish`, `harden`, `adapt`, `clarify`, dll.), mode permukaan, dan panduan native (`ios`, `android`). | Pilih dan gabungkan hanya playbook yang dibutuhkan alur [UI.md](../UI.md) (prioritas: `shape`, `craft-floor`, `audit`, `polish`, `harden`, `adapt`, `clarify`, `critique`). Jangan impor seluruh 39 berkas mentah-mentah. |
| `reference/{live,live-setup,generate,hooks,doctor}.md` (5 berkas) | Panduan khusus fitur runtime engine: mode visual `live`/`generate` (butuh dev server + browser script), `hooks` editor, dan `doctor` diagnostik state engine. | Kecualikan dari paket Markdown portabel inti karena bergantung erat pada binary engine Impeccable dan hook lokal. |
| `reference/degraded/{asset-producer,documenter,finish-reviewer,manual-edit-applier,motion-reviewer}.md` (5 berkas) dan `agents/impeccable_*.toml` (5 berkas) | Pasangan definisi subagent khusus Impeccable (TOML) beserta versi fallback Markdown (`degraded/`) bila delegasi subagent tidak tersedia. | Kecualikan dari impor awal; telaah ulang di Tahap 2 hanya jika peran review tertentu dibutuhkan tanpa mengunci ke format TOML satu runtime. |
| `agents/openai.yaml` | Metadata tampilan UI (`display_name`, `short_description`, `default_prompt`). | Pertahankan sebagai kandidat metadata opsional bila aplikasi tujuan mendukungnya. |
| `scripts/impeccable`, `scripts/impeccable.cmd`, `scripts/VERSION`, `scripts/engine-checksums.txt`, `scripts/command-metadata.json` | Launcher shell POSIX (`#!/bin/sh`) dan Windows (`.cmd`) untuk mencari atau mengunduh binary engine lintas platform (`0.1.51`) dari GitHub Releases (`pbakaus/impeccable/releases`) lalu memverifikasi SHA-256 terhadap `engine-checksums.txt`. Tidak memerlukan Node untuk eksekusi launcher dasar, tetapi membutuhkan akses jaringan bila binary `0.1.51` belum terpasang lokal. | Kecualikan dari paket koleksi portabel inti. Gunakan jalur fallback Markdown-only (`SKILL.md` baris 25) kecuali kurasi Tahap 2–3 memang membutuhkan engine biner terpisah. |
| `scripts/live-browser.js` (569 KB) dan `scripts/live-browser-{dom,ignores,session}.js` | Skrip browser terbundel yang disuntikkan ke halaman pengguna lewat server lokal `http://localhost:PORT/live.js` untuk mode interaktif `live`/`generate`. | Kecualikan dari paket Markdown inti karena terikat pada server engine lokal. |
| `scripts/modern-screenshot.umd.js` (29 KB) | Bundel UMD pustaka pihak ketiga (`modern-screenshot`) tanpa header lisensi/versi inline pada berkas. | Kecualikan dan **tahan** untuk redistribusi/pemakaian ulang hingga lisensi dan atribusi resminya di `NOTICE.md` upstream terverifikasi. |
| `scripts/data/font-index.json` (1,1 MB, 3.076 entri metrik font) dan `scripts/data/font-index-failures.json` | Indeks numerik fitur glif/tipografi (schema 2) tanpa keterangan asal/lisensi dataset di dalam berkas JSON. | Kecualikan dan **tahan** untuk redistribusi hingga asal dataset dan hak distribusinya terverifikasi; tidak diperlukan untuk aturan Markdown portabel. |

## Provenance dan lisensi

- `inventory/sources.toml` mencatat lisensi utama `Apache-2.0` dan notice
  `LICENSE`, `NOTICE.md` pada repo `https://github.com/pbakaus/impeccable`.
- **Belum diperiksa pada pin**: Salinan lokal `~/.agents/skills/impeccable`
  tidak menyertakan `LICENSE` maupun `NOTICE.md` (keduanya berada di root repo
  upstream), dan belum ada clone Git upstream lokal untuk membaca isi kedua
  berkas tersebut pada pin `e3f7ad851177ad61d699dfcb036a9337c5ba16f6`.
- **Tertahan (*held*) untuk pemakaian ulang / impor**:
  1. Seluruh materi `upstream.impeccable` ditahan dari kurasi/ekstraksi Tahap
     2–3 hingga pin `e3f7ad85...`, `LICENSE`, dan `NOTICE.md` diperiksa
     langsung dari repo upstream.
  2. `scripts/modern-screenshot.umd.js` — bundel pihak ketiga tanpa header
     lisensi inline; wajib klarifikasi lisensi & notice bila hendak dipakai.
  3. `scripts/data/font-index.json` dan `scripts/data/font-index-failures.json`
     — asal dataset metrik 3.076 font belum terdokumentasi di dalam berkas.
- Ikuti [aturan atribusi koleksi](../licenses/README.md) sebelum memasukkan
  materi apa pun di tahap berikutnya.

## Bukti dan cara verifikasi ulang

Hasil inspeksi statis lokal (tanpa menjalankan launcher, binary engine, maupun
aktivasi skill):

- Seluruh **68/68** berkas pada `~/.agents/skills/impeccable` dihitung
  manifes SHA-256-nya (`28964d412178953bf1d7865784aedc69df11b7ed42f6ca897c2f5c39202f11a3`).
- Validasi statis struktur & sintaks: **5/5** `.toml` valid (`tomllib`),
  **3/3** `.json` valid (`json.load`), **5/5** `.js` lulus `node --check`
  (Node `v24.20.0`), `scripts/impeccable` lulus `sh -n` (`#!/bin/sh`), dan
  **113/113** tautan Markdown relatif lintas berkas di dalam 50 `.md` memiliki
  target (0 rusak).
- Sweep direktori penemuan, plugin, dan cache lokal mengonfirmasi 1 salinan
  fisik (`~/.agents/skills/impeccable` + symlink `~/.claude/skills/impeccable`)
  serta 1 cache binary engine versi lama di `~/.impeccable/bin/0.1.36` (mismatch
  terhadap `scripts/VERSION` `0.1.51`).
- **Yang belum diverifikasi (blokir penutupan penuh DoD Tahap 1)**: pencocokan
  `content_hash` salinan terpasang terhadap blob Git pada pin
  `e3f7ad851177ad61d699dfcb036a9337c5ba16f6`, serta pemeriksaan teks `LICENSE`
  dan `NOTICE.md` pada pin tersebut (membutuhkan clone upstream lokal atau
  akses jaringan ke GitHub).

Catatan model dan penalaran (untuk evaluasi [MODELS](../control/MODELS.md)):
pemetaan statis lokal ini dilakukan oleh `Gemini 4 Neon` (penalaran `high`);
verifikasi pin upstream & audit lintas model masih menunggu sesi berikutnya.

Untuk mengulang perhitungan `content_hash` salinan terpasang secara lokal:

```sh
python3 -c '
import hashlib
from pathlib import Path
root = Path.home() / ".agents/skills/impeccable"
items = sorted(
    (f".agents/skills/impeccable/{p.relative_to(root).as_posix()}", p)
    for p in root.rglob("*") if p.is_file() or p.is_symlink()
)
lines = [f"{hashlib.sha256(p.read_bytes()).hexdigest()}  {rel}\n" for rel, p in items]
print(hashlib.sha256("".join(lines).encode()).hexdigest(), len(lines))
'
```

Saat clone lokal upstream `pbakaus/impeccable` (atau akses GitHub) tersedia,
cocokkan `content_hash` di atas terhadap `git ls-tree -r --name-only "$revision" -- .agents/skills/impeccable`
untuk `revision = e3f7ad851177ad61d699dfcb036a9337c5ba16f6`, lalu baca
`git show "$revision:LICENSE"` dan `git show "$revision:NOTICE.md"` untuk
menutup dua kriteria DoD yang masih tertahan.

**DoD Tahap 1 — 2/4 (50%, parsial — belum masuk pembilang Tahap 1).**
Kriteria 3 (pembedaan salinan/symlink/cache/runtime termasuk mismatch binary
`0.1.36` vs `0.1.51` dan keputusan awal) serta kriteria 4 (peta & penahanan
lisensi tersimpan di `inventory/`) lulus. Kriteria 1 (verifikasi byte terhadap
pin `e3f7ad85...`) dan kriteria 2 (pemeriksaan `LICENSE` & `NOTICE.md` di root
pin) masih tertahan karena ketiadaan clone Git upstream lokal / jaringan.
