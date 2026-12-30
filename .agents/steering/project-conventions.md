---
inclusion: always
---

# pdf-gate — Project Conventions

## Produk

Validator PDF dua lapis untuk dokumen formal Indonesia: Layer 1 memeriksa kesesuaian isi dengan schema (tipe, struktur, field), Layer 2 memverifikasi tanda tangan digital PKCS#7. Bisa dipakai sebagai library (`validatePDF`) atau CLI (`pdf-validate`). Semua pemrosesan lokal, tanpa jaringan.

Jenis dokumen bawaan: `ijazah`, `transkrip`, `sertifikat` (pendidikan); `ktp`, `kk`, `akte-kelahiran` (kependudukan); `sim`, `passport` (identitas).

`README.md` adalah dokumentasi pengguna paket. Detail teknis ada di `.agents/steering/`.

## Status

| Status | Arti | Exit code CLI |
|---|---|---|
| `VERIFIED` | Layer 1 lolos dan signature sah | `0` |
| `PLAUSIBLE` | Layer 1 lolos, Layer 2 dilewati atau dokumen tidak bertanda tangan | `0` |
| `FAILED` | Layer 1 gagal, parsing gagal, atau signature ada tapi tidak sah | `1` |

## Istilah

| Konsep | Di hasil | Di kode |
|---|---|---|
| Konfigurasi dokumen | schema | `Schema`, `resolveSchema()` |
| Pola pengenal tipe dokumen | — | `fingerprints`, `fingerprintMin` |
| Batas jumlah kata | — | `heuristics.minWords`, `maxWords` |
| Pemeriksaan field | rules | `rules[]`, `passed`, `found` |
| Field wajib hilang | `[N] field wajib tidak ditemukan` | `required` |
| Pemeriksaan isi | Layer 1 | `layer1.passed`, `detectedType` |
| Verifikasi tanda tangan | Layer 2 | `layer2.hasSignature`, `issuer`, `validTo`, `integrityOk` |
| Pembacaan teks scan | OCR | `layer1.ocr` |
| Alasan gagal | `failReason` | string Indonesia atau `null` |
| Tipe dokumen tidak cocok | `Dokumen terdeteksi sebagai "X", bukan "Y"` | Gate 2 di `layer1/detector.js` |

## Bahasa

- Pesan error, `failReason`, dan output CLI ke pengguna berbahasa Indonesia.
- Komentar kode dan pesan pustaka internal berbahasa Inggris seperti kode di sekitarnya.
- README berbahasa Indonesia; nama schema dan kunci JSON berbahasa Inggris.
- Commit dalam bahasa Inggris.

## Nilai yang harus diubah bersamaan

Mengubah satu saja menimbulkan bug atau dokumen yang tidak konsisten.

| Nilai | Tempat |
|---|---|
| Daftar 8 schema bawaan | `src/schemas/index.js` (impor, `BUILTIN_NAMES`, loop registrasi), `category-map.js`, tabel README, `test/schemas.test.js` |
| Default bahasa OCR `['ind','eng']` | `DEFAULT_OCR_LANGUAGES` di `src/utils/sanitizer.js`, fallback `src/ocr/engine.js`, deskripsi `--ocr-langs` di `cli/index.js`, README |
| Batas halaman OCR otomatis 10 | `DEFAULT_OCR_PAGE_LIMIT` di `src/utils/sanitizer.js`, README |
| Batas buffer 100 MB | `MAX_BUFFER_SIZE` di `src/utils/sanitizer.js`, pesan di `cli/index.js`, README |
| Timeout regex 5s dan batas 100 match | `src/utils/sanitizer.js` (`safeRegexTest`), `src/layer1/validator.js` (`MAX_EXEC_TIME`, `SAFE_MATCH_LIMIT`), README |
| Semantik status dan decision tree | `src/index.js`, `src/types.js`, exit code `cli/index.js`, README |
| Key opsi yang diizinkan | `ALLOWED_OPTIONS_KEYS` di `src/utils/sanitizer.js`, `src/types.js`, README |
| Daftar `files` tarball | `package.json` `files`, `npm run check:pack`, README struktur |
| Versi paket | `package.json`, badge `v0.1.0` di `demo/public/index.html` |
