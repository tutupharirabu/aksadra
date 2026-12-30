---
inclusion: always
---

# pdf-gate — Structure

File ini menjelaskan isi repo, letak kode baru, dan kontrak antar-modul.

## Pohon direktori

```text
src/
├── index.js                    API publik: validatePDF(), decision tree, re-export
├── types.js                    typedef JSDoc (tanpa runtime)
├── layer1/
│   ├── index.js                orkestrasi 4 gate
│   ├── detector.js             fingerprint dan deteksi tipe silang
│   ├── heuristic.js            jumlah kata, distribusi spasial, anomali
│   └── validator.js            validasi rule per field, Regex aman
├── layer2/index.js             pembungkus verifikasi PKCS#7
├── schemas/
│   ├── index.js                registry, validateSchema, resolve/register/load
│   ├── category-map.js         kategori PENDIDIKAN/KEPENDUDUKAN/IDENTITAS
│   └── <nama>.js               8 schema bawaan
├── generator/                  generate schema dari template PDF (6 modul)
├── ocr/                        rasterizer, engine tesseract, traineddata, standard_fonts
├── utils/
│   ├── sanitizer.js            batas buffer/opsi, isSafeFilePath, safeRegexTest
│   ├── zero-trust.js           assertNoNetwork, zeroBuffer, createSecureContext
│   ├── pdf-parser.js           ekstraksi teks + item spasial via pdfjs-dist
│   └── pattern-parser.js       string `/pattern/flags` menjadi RegExp
cli/index.js                    binary pdf-validate
demo/                           server Express + UI statis, tidak dipublikasikan
examples/                       contoh schema kustom JSON/JS
test/                           11 suite Jest
.github/workflows/              ci.yml, codeql.yml
.agents/                        rules/ dan steering/
```

## Alur validasi

1. `validatePDF(buffer, options)` memeriksa buffer (`sanitizeBuffer`) dan opsi (`sanitizeOptions`).
2. `resolveSchema()` mengambil schema bawaan atau kustom, lalu pre-check ReDoS atas setiap regex rule.
3. `parsePdf()` mengekstrak `fullText`, `items`, `pageCount`.
4. Jika teks kosong (atau `ocr: true`), `runOcr()` jalan lazy; kegagalan OCR dicatat di `layer1.ocr.error` dan tidak menghentikan validasi.
5. Layer 1 dan Layer 2 berjalan paralel.
6. Decision tree:

| Kondisi | Status |
|---|---|
| `layer1.passed` false | `FAILED` |
| `skipLayer2` true | `PLAUSIBLE` |
| `layer2.passed` true | `VERIFIED` |
| tidak ada signature | `PLAUSIBLE` |
| signature ada tapi gagal | `FAILED` |

## Penempatan

| Yang ditambah | Tempat |
|---|---|
| Schema bawaan baru | `src/schemas/<nama>.js`, impor + `BUILTIN_NAMES` + loop registrasi di `src/schemas/index.js`, `category-map.js`, README, `test/schemas.test.js` |
| Pemeriksaan field baru | `src/layer1/validator.js` dan/atau `src/types.js` |
| Opsi `validatePDF()` baru | `ALLOWED_OPTIONS_KEYS` di `src/utils/sanitizer.js`, `src/types.js`, `src/index.js`, README |
| Flag CLI baru | `cli/index.js`, README |
| Pesan error/failReason | `src/index.js`, `src/layer1/validator.js`, README tabel error |
| Aturan keamanan buffer/path/regex | `src/utils/sanitizer.js` atau `zero-trust.js`, `test/security-fixes.test.js` |
| Modul OCR | `src/ocr/`, tetap lazy dan tanpa jaringan |
| Schema kustom contoh | `examples/` |

## Kontrak schema

```js
{
  name: 'ktp',
  label: 'KTP Digital',
  fingerprints: [/.../],
  fingerprintMin: 2,
  heuristics: { minWords: 15, maxWords: 200 },
  rules: [{ id: 'nik', label: 'Nomor Induk Kependudukan', pattern: /.../, required: true }]
}
```

- Schema bawaan immutable: `registerSchema()` tidak boleh menimpa atau menghapus nama di `BUILTIN_NAMES`.
- Rule opsional yang gagal tidak menggugurkan Layer 1; rule wajib yang gagal menggugurkan.
- Schema dari JSON memakai string `/pattern/flags` lewat `parsePattern()`; dari `.js` memakai `RegExp` native.

## Kontrak CLI

- Exit code `0` untuk `VERIFIED`/`PLAUSIBLE`, `1` untuk `FAILED` atau error.
- `--quiet` hanya mencetak status; `--json` mencetak hasil yang sama dengan API (RegExp diserialisasi sebagai string).
- Buffer file di-zero di `finally` sebelum keluar.
