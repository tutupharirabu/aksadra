# pdf-gate — Agent Rules

Aturan yang mengikat semua agent di repo ini, melengkapi `AGENTS.md` dan `.agents/steering/**`. Kalau bertentangan, ikuti `engineering-rules.md` §Rule precedence.

| File | Kapan dibaca |
|---|---|
| `engineering-rules.md` | Setiap task |
| `security-rules.md` | Menyentuh input PDF, regex, path file, OCR, signature, buffer, atau dependensi |
| `design-rules.md` | Menyentuh UI demo di `demo/public/` |

`design-rules.md` hanya berlaku untuk UI demo (tidak dipublikasikan ke npm); inti proyek tetap library dan CLI.

`description` dan `globs` di frontmatter membuat omp menampilkan aturan ini otomatis di daftar aturannya. Agent lain menemukannya lewat `AGENTS.md`.

## Skills routing

Pilih satu skill yang paling khusus. Tabel ini titik awal, bukan daftar larangan.

| Tugas | Skill |
|---|---|
| Penyebab bug belum jelas | `investigate-first` |
| Perbaikan bug terarah | `surgical-patch` |
| Fitur baru | `lean-build` |
| Refactor tanpa mengubah perilaku | `safe-refactor` |
| Perubahan bentuk hasil, schema, atau opsi API | `migration` |
| Audit rencana sebelum eksekusi | `plan-audit` |
| Validasi akhir | `verify-and-stop` |
| Review kode | `code-review-expert`, `ponytail-review` |
| Audit keamanan | `security-reviewer` (agent), `npm-security-best-practices` |
| Bekerja dengan berkas PDF | `pdf` |

Untuk pustaka pihak ketiga (pdfjs-dist, tesseract.js, @ninja-labs/verify-pdf), cek versi di `package.json` dan dokumentasi yang terpasang, bukan ingatan.

## Agents routing

| Agent | Kapan dipakai |
|---|---|
| `scout` | Lokasi kode belum diketahui |
| `task` | Implementasi multi-langkah |
| `sonic` | Perubahan mekanis dengan hasil yang sudah pasti |
| `reviewer` | Review perubahan sebelum commit |
| `qa-verifier` | Menjalankan dan memeriksa hasil uji |
| `security-reviewer` | Audit jalur input tidak tepercaya |

Saat mendelegasikan, beri setiap agent file yang tidak beririsan. `src/index.js`, `src/schemas/index.js`, dan `src/utils/sanitizer.js` dipakai banyak bagian, jadi hanya satu pemilik per putaran. Agent utama menjalankan typecheck dan uji terakhir.
