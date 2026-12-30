# Aksadra — Agent Entry Point

Validator PDF dua lapis untuk dokumen formal Indonesia: Layer 1 memeriksa kesesuaian isi dengan schema, Layer 2 memverifikasi tanda tangan digital PKCS#7. Library Node.js ESM dan CLI (`pdf-validate`), semua pemrosesan lokal tanpa jaringan. Repo ini publik.

## Baca dulu

Setiap task:

1. `.agents/steering/project-conventions.md` — produk, status, istilah, nilai yang harus diubah bersamaan
2. `.agents/steering/structure.md` — letak kode, alur validasi, kontrak schema dan CLI
3. `.agents/steering/tech.md` — stack, perintah, verifikasi, CI, publish
4. `.agents/rules/engineering-rules.md` — scope, kode, git, definisi selesai

Sesuai pekerjaan:

- Menyentuh input PDF, regex, path file, OCR, signature, buffer, atau dependensi: `.agents/rules/security-rules.md`
- Menyentuh UI demo (`demo/public/`): `.agents/rules/design-rules.md`

Routing skill dan agent: `.agents/rules/README.md`.

## Non-negotiables

- Pipeline inti tidak pernah membuka koneksi jaringan; OCR memakai traineddata lokal yang di-bundle dan diimpor lazy.
- Semua input tidak tepercaya melewati `sanitizeBuffer()`/`sanitizeOptions()`; path file lewat `isSafeFilePath()`; regex schema lewat `safeRegexTest()`.
- `validatePDF()` tetap sumber logika status; CLI hanya meneruskan dan memetakan exit code.
- Tipe diperiksa lewat JSDoc: `npm run typecheck` harus bersih.
- Fixture PDF berisi data pribadi tidak pernah di-commit.
- Commit, push, dan publish hanya saat diminta.
- Branch kerja yang sudah di-merge dihapus di lokal dan remote; `main` dan `development` adalah branch permanen dan tidak dihapus.

## Perintah utama

```sh
npm test            # suite Jest (ESM flag sudah ada di script)
npm run typecheck   # tsc --noEmit
npm run check:pack  # cek isi tarball
npm run demo        # server demo lokal (dev-only)
```
