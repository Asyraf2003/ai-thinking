# Memulihkan pekerjaan setelah interupsi

Baca [AGENTS.md](../AGENTS.md) dan [titik lanjut](CURRENT_STATE.md).
Gunakan [alur kerja](../control/WORKFLOW.md) untuk memilih tindakan sesuai
status dan [kriteria selesai](../control/DOD.md) untuk menilai hasil parsial.

## Periksa checkout

Jalankan dari root repo. Periksa working tree, index, file baru, commit parsial
sejak checkpoint terakhir, dan status sinkronisasi terhadap remote.

```sh
git status -sb --untracked-files=all
git branch -vv
git log -5 --oneline
git diff
git diff --cached
git log -1 -p -- work/CURRENT_STATE.md
git log --oneline origin/main..HEAD
```

Ambil hash commit terakhir `work/CURRENT_STATE.md` dari perintah di atas, lalu
periksa seluruh commit yang terjadi sesudahnya (jika ada) dengan:

```sh
git log --stat <commit-terakhir-CURRENT_STATE>..HEAD
```

Jika output hash kosong (misalnya pada *shallow clone* yang tidak memuat commit
`CURRENT_STATE.md`), periksa kedalaman riwayat terlebih dulu sebelum menyimpulkan
tidak ada commit parsial. Jika branch saat ini memiliki upstream di remote,
periksa juga commit lokal yang belum di-push dengan `git log --oneline @{u}..HEAD`.

Gunakan temuan di atas untuk menangani jenis interupsi berikut:

- **Sebelum operasi substantif atau saat analisis** — jika status `AKTIF` tanpa
  perubahan file target, mulai ulang dari langkah verifikasi atau pemetaan
  pertama yang belum memiliki bukti di [inventory/](../inventory/README.md).
- **Di tengah edit atau penulisan ulang state** — pertahankan pekerjaan
  pengguna. Jika `work/CURRENT_STATE.md` sendiri terpotong atau tidak konsisten
  di working tree, bandingkan `git diff -- work/CURRENT_STATE.md` dengan
  `git show HEAD:work/CURRENT_STATE.md` agar batas, hambatan, dan catatan
  terbuka lintas unit tidak hilang.
- **Sesudah verifikasi sebelum checkpoint** — bila hasil uji tidak tercatat di
  `inventory/` maupun `CURRENT_STATE.md`, anggap belum teruji sampai bukti
  valid ditemukan di output lokal atau uji minimal yang aman diulang.
- **Di antara commit per file** — bila `git log --stat <commit-terakhir-CURRENT_STATE>..HEAD`
  menampilkan commit, artinya rangkaian commit terputus sebelum checkpoint
  penutup. Periksa seluruh commit tersebut terhadap DoD sebelum melanjutkan
  commit sisa atau memperbarui `CURRENT_STATE.md`.
- **Sesudah commit lokal sebelum push** — bila `git branch -vv` tidak memiliki
  upstream atau masih `ahead`, commit hanya tersimpan lokal dan belum tersedia
  di perangkat lain. Jangan menduplikasi commit; periksa izin sebelum push.
- **Operasi berefek eksternal** — di mesin asal maupun perangkat lain, cek
  keadaan aktual di luar repo (instalasi, symlink, commit remote, PR) sebelum
  mengulang tindakan yang punya efek samping.

## Verifikasi sesi bersamaan (concurrency)

Sebelum mengambil alih status `AKTIF` atau memodifikasi checkout yang kotor,
periksa indikator berikut:

- keberadaan `.git/index.lock`,
- daftar worktree aktif lewat `git worktree list`,
- stempel waktu pembaruan di `work/CURRENT_STATE.md`, dan
- waktu modifikasi terakhir (`ls -lt` atau `stat`) pada file yang berubah.

Perlakukan semua indikator ini sebagai sinyal yang memerlukan verifikasi
kontekstual, bukan bukti mutlak. Jangan mengasumsikan stempel waktu lama berarti
sesi sebelumnya sudah berhenti (agen bisa sedang menunggu proses atau jaringan
lama), dan jangan mengasumsikan stempel waktu baru berarti ada penulis lain
yang masih aktif (agen bisa baru berhenti tepat setelah menulis file). Di mesin
yang sama, periksa apakah file atau proses terkait masih berubah; jika status
penulis masih meragukan, berhenti dan konfirmasi ke pemilik.

## Cari bukti yang kurang dan cek bukti usang

- **Di mesin asal**, buka output CLI, laporan uji, atau sesi yang sudah ada
  dengan mencocokkan direktori kerja, revisi, waktu, dan tugas. Jika diperlukan,
  `.local/session.md` **di root repo** bisa menyimpan penunjuk privat ke alat,
  lokasi, dan bagian data relevan (lokasi sesi bergantung masing-masing CLI,
  misalnya `~/.codex/sessions/YYYY/MM/DD/` untuk Codex). Baca hanya bagian yang
  menjawab pertanyaan.
- **Tanpa riwayat CLI atau tanpa CodeGraph**, jangan berhenti atau meminta
  pemilik merekonstruksi konteks percakapan. Pemulihan inti tidak boleh
  bergantung pada vendor tertentu, riwayat chat, memori proprietari, maupun
  CodeGraph. Jika log CLI tidak ada/tidak terbaca lintas alat atau indeks
  CodeGraph tidak tersedia/tidak cocok dengan `HEAD`, gunakan checkout, riwayat
  Git, [inventory/](../inventory/README.md), `rg`, dan baca file langsung lalu
  ulangi hanya pemeriksaan minimal yang aman.
- **Di perangkat lain**, cari branch kerja dan commit terakhir yang dibagikan
  di remote. Gunakan bukti di `inventory/`, `CURRENT_STATE.md`, dan PR.
  Perubahan lokal yang belum di-push harus dipulihkan dari mesin asal atau
  cadangannya.
- **Deteksi bukti usang (*stale evidence*)**, bandingkan revisi atau hash
  terverifikasi yang tercatat di `inventory/` dengan `revision` saat ini di
  [sources.toml](../inventory/sources.toml) (atau hash salinan lokal). Jika
  revisi sumber berubah, tandai bukti lama sebagai usang dan ulangi hanya
  pemeriksaan yang terdampak.

Jangan masukkan identitas sesi, path pribadi, kredensial, data proyek privat,
atau log mentah ke commit, issue, maupun PR. Direktori `.local/` diabaikan oleh
`.gitignore` pada level mana pun, tetapi tetap periksa diff sebelum commit.

## Isi minimum titik lanjut

| Bagian | Yang dibutuhkan pengganti |
| --- | --- |
| Status dan unit | Satu status dari alur kerja, waktu pembaruan (indikator konteks), tahap, dan target saat ini |
| Acuan | Branch, status sinkronisasi (lokal/push), revisi input, dan lokasi hasil di `inventory/` atau file tujuan |
| Batas dan catatan terbuka | Lingkup izin, pekerjaan tertunda, hambatan aktif, dan catatan lintas unit yang belum selesai |
| Syarat selesai | Kriteria relevan yang dapat diperiksa |
| Bukti | Hasil terakhir yang bisa diulang (pisahkan simulasi vs runtime nyata), lokasi bukti, dan bagian yang belum teruji |
| Berikutnya | Satu tindakan konkret atau keputusan yang ditunggu |

Gunakan format ini di satu file yang sama. Pertahankan batas, hambatan, dan
catatan lintas unit yang masih berlaku sampai tuntas atau dipindahkan ke file
pemiliknya.
