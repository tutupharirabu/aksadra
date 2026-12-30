---
description: Aturan keamanan pdf-gate - zero-trust, input PDF, regex, path, OCR, signature, buffer, dan dependensi.
globs: ["src/**/*.js", "cli/**/*.js", "demo/**/*.js", "package.json", "test/security-fixes.test.js", ".github/workflows/**"]
---

# pdf-gate — Security Rules

Risikonya ada di PDF yang tidak dipercaya: isi teks, regex dari schema, ukuran file, path dari CLI, dan signature digital yang diverifikasi.

## Zero-trust dan jaringan

- Pemrosesan inti tidak pernah membuka koneksi jaringan. Jangan menambah `fetch`, unduhan traineddata, atau telemetri di `src/` atau `cli/`.
- OCR memakai tesseract.js WASM lokal dengan traineddata yang di-bundle; jangan mengubahnya menjadi unduhan CDN.
- `ZERO_TRUST_MODE` tetap `true`. `assertNoNetwork()` hanya peringatan best-effort, bukan izin untuk memanggil jaringan.

## Input dan opsi

- Setiap buffer masuk lewat `sanitizeBuffer()`: tipe, panjang valid, non-kosong, guard prototype pollution, dan batas `MAX_BUFFER_SIZE` (100 MB).
- Opsi `validatePDF()` melewati `sanitizeOptions()` dengan whitelist `ALLOWED_OPTIONS_KEYS`. Opsi baru harus ditambahkan ke whitelist itu dan ke `types.js`.
- Key `__proto__`, `constructor`, dan `prototype` ditolak di buffer maupun `options.schema`. Jangan melonggarkan pemeriksaan ini.

## ReDoS

- Regex di schema adalah input tidak tepercaya. Semua eksekusi lewat `safeRegexTest()` (timeout 5s, batas 100 match) atau validator yang menghitung waktu dan match per regex.
- Sebelum rule dijalankan ke teks panjang, `src/index.js` menjalankan pre-check `safeRegexTest(rule.pattern, 'SAFE_PROBE_STRING', 1000)`. Pertahankan itu.
- Pola dengan nested quantifier ditolak `parsePattern()`/deteksi pola malicious. Jangan menulis regex baru dengan nested quantifier.
- Batas input regex Layer 1 (`MAX_INPUT_SIZE`, 1 MB) tidak boleh dihapus untuk meloloskan dokumen besar.

## Path dan file

- Semua path dari pengguna lewat `isSafeFilePath()` yang menolak `..` dan null byte. CLI memeriksa file input, `--schema-file`, `--generate-schema`, dan `--output`.
- `loadSchemaFromFile()` tetap memakai `allowedRoot` kecuali path yang memang berasal dari operator CLI.
- Jangan menulis fixture PDF berisi data pribadi ke repo; `.gitignore` menutup `test/*.pdf` dan `test/fixtures/*.pdf`. Jangan mengembalikannya ke tracked.

## Buffer dan data sensitif

- CLI men-zero `zeroBuffer(buffer)` di blok `finally` setelah validasi. Pertahankan pelepasan buffer itu saat menambah jalur baru.
- Jangan menyalin atau menyimpan isi PDF di log, error, atau file sementara.
- Pesan `failReason` harus jujur: kegagalan OCR dicatat di `layer1.ocr.error` dan tidak boleh membuat dokumen seolah lolos atau gagal tanpa sebab.

## Layer 2

- Signature diverifikasi `@ninja-labs/verify-pdf` dengan dukungan `trustedIssuers` (allowlist issuer). Jangan membuang pemeriksaan issuer, masa berlaku sertifikat, atau integritas.
- Melewati Layer 2 (`--skip-crypto`/`skipLayer2`) hanya pilihan eksplisit pemanggil dan hasilnya `PLAUSIBLE`, bukan `VERIFIED`.
- Sertifikat expired atau integritas gagal tidak boleh diturunkan statusnya.

## Dependensi

- Jalankan `npm audit` sebelum menambah atau memperbarui paket, dan commit `package-lock.json` bersamanya.
- Jangan menjalankan `npm audit fix --force`.
- `express` dan `multer` hanya untuk `demo/` yang tidak dipublikasikan; tetap di `devDependencies`.
- Sebelum rilis, `npm run check:pack` harus memastikan tarball hanya berisi `src/`, `cli/`, `README.md`, `LICENSE` — tanpa fixture, traineddata di luar `src/`, atau berkas rahasia.
