---
inclusion: always
---

# Aksadra — Tech

## Stack

| Bagian | Pilihan |
|---|---|
| Bahasa | JavaScript ESM, JSDoc diperiksa `tsc --noEmit` (`strict`, `checkJs`) |
| Runtime | Node ≥ 22, npm (`package-lock.json`) |
| Parsing PDF | `pdfjs-dist`, teks dan metadata spasial per item |
| Layer 2 | `@ninja-labs/verify-pdf` (PKCS#7) |
| OCR | `tesseract.js` v6 WASM + `@napi-rs/canvas` untuk rasterisasi, diimpor lazy |
| CLI | `commander` + `picocolors` |
| Demo | Express + multer, dev-only, tidak ikut tarball |
| Uji | Jest (`node --experimental-vm-modules`), 11 suite di `test/` |
| Distribusi | npm publik `aksadra`, bin `pdf-validate` |

## Perintah

```sh
npm install
npm test                 # seluruh suite
npm run typecheck        # tsc --noEmit
npm run check:pack       # npm pack --dry-run, cek isi tarball
npm run test:coverage
npm run demo             # server demo, PORT default 3000
```

Uji CLI bisa dijalankan langsung: `node cli/index.js <file> --schema <name>`. Jangan pakai port 3000 kalau dipakai project lain; set `PORT` saat menjalankan demo.

## Env

Tidak ada env untuk pemrosesan inti. Demo membaca `PORT` dan `HOST`. Publikasi ke npm publik memakai kredensial npm lokal; `.npmrc` repo hanya berisi `legacy-peer-deps=true`.

## Verifikasi

| Perubahan | Minimal yang dijalankan |
|---|---|
| Dokumen atau komentar | Tidak perlu |
| `src/schemas/**` | `npm run typecheck`, `npx jest test/schemas.test.js`, dan suite layer yang terdampak |
| `src/layer1/**` | `npm run typecheck`, `npx jest test/layer1.test.js test/layer2-regression.test.js` |
| `src/layer2/**` | `npm run typecheck`, `npx jest test/layer2.test.js test/layer2-regression.test.js` |
| `src/utils/**` | `npm run typecheck`, `npx jest test/security-fixes.test.js` dan suite pemakainya |
| `src/index.js` | `npm run typecheck`, `npx jest test/integration.test.js test/security-fixes.test.js` |
| `src/ocr/**` | `npm run typecheck`, `npx jest test/ocr.test.js test/ocr-failure.test.js` |
| `src/generator/**` | `npm run typecheck`, `npx jest test/generator.test.js` |
| `cli/index.js` | `npm run typecheck`, `npx jest test/cli.test.js` |
| `demo/**` | `npm run typecheck`, uji endpoint `/api/schemas` dan upload PDF |
| `package.json` atau isi tarball | `npm run typecheck`, `npm run check:pack`, dan suite terkait |

Jest butuh `--experimental-vm-modules`; script `npm test` sudah memasangnya. Jalankan satu file lewat `node --experimental-vm-modules node_modules/.bin/jest test/<file>`.

## CI

`.github/workflows/ci.yml` menjalankan `npm ci`, `npm run typecheck`, `npm test`, dan `npm run check:pack` di Node 22 untuk push ke `development` dan `main` serta pull request. `codeql.yml` menjalankan CodeQL.

## Publikasi

Belum ada deploy situs. Rilis lewat tag `v<versi>` (mis. `v0.1.1`) yang menjalankan `.github/workflows/publish.yml`: job `pack` menjalankan `npm ci`, typecheck, test, `check:pack`, lalu `npm pack`; job `publish` menerbitkan `aksadra` ke npm publik (trusted publishing/OIDC — trusted publisher harus dikonfigurasi di npmjs untuk repo dan workflow ini); job `github-packages` menerbitkan tarball yang sama sebagai `@tutupharirabu/aksadra` ke GitHub Packages memakai `GITHUB_TOKEN`. `package.json` `repository` menautkan paket ke repo GitHub. Jangan tag/publish tanpa diminta. Tarball dibatasi oleh `files` di `package.json`: `src/`, `cli/`, `README.md`, `LICENSE`.
