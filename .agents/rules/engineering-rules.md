---
description: Aturan kerja Aksadra - scope, kode, git, verifikasi, dan definisi selesai. Baca di setiap task.
---

# Aksadra — Engineering Rules

## Hard rules

- Jangan mengarang hasil verifikasi. Laporkan hanya perintah dan uji yang benar-benar dijalankan.
- Jangan commit, push, atau publish tanpa diminta. Repo ini publik dan package dipublikasikan ke npm publik.
- Jangan mencetak atau meng-commit isi `.env`, token, atau fixture PDF berisi data pribadi.
- Jangan meninggalkan placeholder, stub, mock, `TODO`, atau fallback palsu.
- Jangan melemahkan zero-trust, validasi input, batas ukuran, atau timeout regex demi meloloskan fitur.

## Rule precedence

1. Instruksi langsung user di sesi berjalan.
2. `.agents/steering/**`.
3. `.agents/rules/**`.
4. `AGENTS.md`, lalu `README.md`.

Aturan keamanan tidak kalah oleh preferensi gaya. Kalau kode dan dokumen berbeda, perbaiki salah satunya di perubahan yang sama.

## Sebelum mengubah kode

1. Baca file yang diubah dan semua pemanggilnya.
2. Cek tabel "Nilai yang harus diubah bersamaan" di `project-conventions.md`.
3. Pakai ulang pola yang sudah ada (`sanitizeOptions`, `parsePattern`, typedef JSDoc). Jangan membuat konvensi kedua.
4. Untuk bug yang penyebabnya belum terbukti, reproduksi dulu sebelum menambal.

## Scope

- Kerjakan yang diminta saja. Masalah lain cukup dilaporkan.
- Hapus kode yang dibuat usang oleh perubahanmu, termasuk ekspor, komentar, dan baris README.
- Ajukan proposal dulu sebelum mengubah bentuk `ValidationResult`, opsi `validatePDF()`, bentuk schema, flag atau exit code CLI, atau semantik status `VERIFIED`/`PLAUSIBLE`/`FAILED`.

## Kode

- JavaScript ESM (`"type": "module"`), Node ≥ 22. Tidak ada berkas `.ts`; tipe lewat JSDoc yang diperiksa `tsc --noEmit` dengan `strict` dan `checkJs`.
- Impor relatif memakai ekstensi `.js`. Hindari `any`; kalau pustaka tanpa tipe harus diimpor, bungkus dengan `@ts-expect-error` beralasan seperti di `src/layer2/index.js`.
- Validasi dilakukan di tepi: buffer dan opsi di `sanitizeBuffer()`/`sanitizeOptions()`, schema di `src/schemas/index.js`, path file di `isSafeFilePath()`.
- Pipeline inti (`validatePDF`) tetap < 50KB dan tanpa jaringan. OCR, canvas, dan tesseract hanya boleh diimpor lazy di dalam `src/ocr/` saat dibutuhkan.
- Jangan mengubah `zeroBuffer()` atau urutan pemanggilannya tanpa alasan keamanan yang jelas.
- Komentar satu baris, hanya untuk "mengapa" yang tidak terlihat dari kode. Ikuti bahasa yang sudah dipakai di file itu (komentar kode Inggris, pesan `failReason` dan error ke pengguna Indonesia).

## Git

- Branch: `development` untuk semua proses dev. `main` hanya untuk rilis stabil. Cabut branch kerja dari `development`, buka PR ke `development`, dan PR ke `main` hanya saat rilis.
- Setelah PR di-merge, hapus branch kerjanya yang sudah merge di lokal dan remote (`git branch -d <branch>`, `git push origin --delete <branch>`, lalu `git fetch --prune`). Jangan hapus `main` dan `development`; keduanya branch permanen.
- Format commit: `<type>(<scope>): <ringkas>` dalam bahasa Inggris. Tipe: `feat`, `fix`, `perf`, `style`, `refactor`, `docs`, `chore`, `test`. Scope yang sudah dipakai: `layer1`, `layer2`, `ocr`, `schemas`, `generator`, `sanitizer`, `cli`, `security`, `deps`.
- **Satu commit untuk satu tema besar.** Perubahan yang tidak berkaitan tidak digabung.
- **Rencana dan catatan kerja agent (`plans/`, laporan audit, screenshot uji) tidak pernah masuk repo.**
- Fixture PDF berisi data pribadi tetap lokal dan tidak pernah di-commit.

## Definisi selesai

- Perilaku yang diminta jalan lewat API atau CLI, bukan hanya lolos typecheck.
- Verifikasi sesuai `tech.md` §Verifikasi sudah dijalankan setelah edit terakhir.
- Tidak ada file sementara, server demo yang masih hidup, atau perubahan di luar scope.
- Dokumen yang terdampak ikut diperbarui: schema atau flag CLI → `README.md`; kontrak modul atau alur → `structure.md`; perintah, dependensi, atau publish → `tech.md`.

## Laporan akhir

Sebutkan hasil, file yang berubah, pemeriksaan yang dijalankan, dan yang belum diuji.
