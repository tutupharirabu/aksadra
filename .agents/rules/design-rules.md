---
description: Aturan desain UI demo pdf-gate - token, komponen, state, copy, aksesibilitas, dan polish. Baca saat menyentuh demo/public.
globs: ["demo/public/**"]
---

# pdf-gate — Design Rules

Berlaku hanya untuk UI demo (`demo/public/index.html`, `style.css`, `app.js`). Demo tidak ikut tarball npm. Aturan keamanan (`security-rules.md`) mengalahkan aturan desain.

## Arah visual

- Dark glassmorphism dengan primary indigo, tiga warna status, font Outfit, dan skala radius yang sudah ada. Jangan rebrand atau menggantinya dengan template generik.
- Satu kolom (maks. 900px), satu aksi utama per state: validasi, lalu validasi dokumen lain.
- CSS biasa dengan custom properties, JavaScript tanpa framework atau build step. Jangan menambah dependency, CDN, atau request runtime. Google Fonts (Outfit, weight 400/500/600/700) satu-satunya aset eksternal.
- Referensi (21st, Uizze) hanya untuk struktur dan perilaku. Jangan menyalin brand, warna, aset, atau teksnya.

## Token

Sumber kebenaran: `:root` di `demo/public/style.css`. Pakai token; jangan menambah nilai baru jika token yang ada cocok.

| Token | Nilai | Pakai untuk |
|---|---|---|
| `--bg-color` | `#080c14` | Latar halaman |
| `--card-bg`, `--card-border` | `rgba(17,24,39,0.7)`, `rgba(255,255,255,0.07)` | Card |
| `--text-primary` | `#f3f4f6` | Teks utama, focus ring |
| `--text-secondary` | `#9ca3af` | Label, deskripsi |
| `--text-muted` | `#848c9b` | Teks tersier. Jangan digelapkan: kontras di card 5,4:1 |
| `--color-primary` | `#6366f1` | Aksen, border aktif, ikon |
| `--color-primary-strong`, `-hover` | `#4f46e5`, `#4338ca` | Latar tombol berteks putih (6,3:1; `#6366f1` hanya 4,47:1) |
| `--color-verified` / `plausible` / `failed` | `#10b981` / `#f59e0b` / `#f43f5e` | Status, dengan pasangan `-glow` dan `-gradient` |
| `--card-radius`, `--inner-radius` | `20px`, `12px` | Card; kontrol dan item di dalamnya |
| `--duration`, `--ease-out` | `150ms`, `cubic-bezier(0.23,1,0.32,1)` | Semua transition |
| `--focus-ring` | `2px solid var(--text-primary)` | Semua focus |
| `--z-behind`, `--z-raised` | `-1`, `1` | Glow; konten di atas file input |

Breakpoint: `max-width: 599px` (padding card 20px, grid metadata 3 kolom dengan nama berkas selebar baris) dan `min-width: 768px` (layer 2 kolom, grid metadata `2fr 1fr 1fr 1fr`).

## Komponen dan class

| Komponen | Class | Catatan |
|---|---|---|
| Card | `.card` | Tidak interaktif, jadi tanpa efek hover |
| Select schema | `.select-wrapper select` | Wajib punya `<label for>` |
| Toggle | `label.checkbox-group` > `.toggle-switch` + `.slider` | `role="switch"`; seluruh label adalah hit area |
| Dropzone | `.drag-zone`, `.drag-content`, `.file-selected-info`, `.file-input` | Dua state ditumpuk di satu grid cell, diganti lewat `visibility` |
| Tombol utama | `.btn-submit`, `.submit-hint` | Hint menjelaskan kenapa tombol nonaktif |
| Tombol sekunder | `.btn-secondary` | Tinggi minimum 44px |
| Hapus berkas | `.btn-remove-file` | Visual 32px, hit area 44px lewat `::before`, punya `aria-label` |
| Error form | `.form-error` (`role="alert"`) | Menggantikan `alert()` |
| Header hasil | `.result-header-card.state-{verified,plausible,failed}` | Ikon, teks status, alasan |
| Metadata | `.meta-grid` > `.card.meta-item` | |
| Badge layer | `.layer-status-badge.status-{ok,warn,fail}` | Selalu berteks, bukan warna saja |
| Aturan schema | `.rule-item.rule-{passed,failed,warning}`, `.badge-required`, `.rules-empty` | Ikon centang, silang, dan minus berbeda bentuk; teks `.sr-only` |
| Signature | `.sig-status-card.status-{verified,skipped,failed}`, `.sig-info-item`, `.is-good` / `.is-bad` | |
| Hanya untuk screen reader | `.sr-only`, `#live-status` | |

## State

Setiap perubahan UI harus tetap menangani semua state ini:

- Schema: memuat, siap, gagal dimuat (pesan + cara memulihkan).
- Berkas: kosong, drag-over, terpilih, ditolak karena bukan PDF.
- Submit: nonaktif dengan alasan, siap.
- Loading: heading menerima focus; spinner dekoratif.
- Request gagal (server menolak, 413, 429, jaringan): kembali ke form, berkas tetap terpilih, pesan di `.form-error`.
- Hasil: `VERIFIED`, `PLAUSIBLE`, `FAILED`; aturan kosong (dokumen berhenti di gate awal); Layer 2 dilewati, tanpa signature, tidak dijalankan (PDF gagal dibaca), sah, tidak sah.

Perpindahan view memindahkan focus: submit ke judul loading, hasil ke `#status-text`, error ke tombol submit, restart ke select.

## Copy dan tipografi

- UI berbahasa Indonesia, ditulis asli, bukan terjemahan kata per kata. Istilah produk (`VERIFIED`, `PLAUSIBLE`, `FAILED`, `PASSED`, `SKIPPED`, `Layer 1`, `Layer 2`) tetap.
- Jangan memakai "·" sebagai pemisah. Pakai `…` dan kutip melengkung “ ”.
- Pesan error menyebut apa yang terjadi dan langkah berikutnya. State kosong menjelaskan kenapa kosong.
- `-webkit-font-smoothing: antialiased` di body; `text-wrap: balance` pada heading.
- Angka yang berubah (ukuran, durasi, jumlah, tanggal) memakai `font-variant-numeric: tabular-nums`.
- Weight tidak berubah saat hover, focus, atau terpilih. Hanya weight yang dimuat (400-700).
- Teks panjang (nama berkas, subject sertifikat, snippet) tidak boleh melebarkan halaman: ellipsis atau `overflow-wrap: anywhere`, dengan `minmax(0, 1fr)` pada grid.

## Aksesibilitas dan polish

- Jangan menghapus outline. Focus memakai `--focus-ring` netral; elemen transparan (file input, checkbox) menggambar ring di elemen yang terlihat.
- Hit area minimal 44x44px; perluas dengan pseudo-element, tanpa tumpang tindih.
- Tanpa `transition: all`. Sebutkan properti, `--duration` `--ease-out`. Hover dibungkus `@media (hover: hover)` dan tidak mengubah layout. Tombol ditekan `scale(0.97)`.
- `prefers-reduced-motion`: transition dan scale mati, spinner berganti menjadi fade.
- Elemen dekoratif: `aria-hidden`, `pointer-events: none`. SVG selalu punya `width` dan `height`; ikon dari JavaScript lewat helper `icon()`.
- Scrollbar halaman dibiarkan native (`color-scheme: dark`).
- Status tidak pernah disampaikan lewat warna saja.
- Semua nilai dari PDF (snippet kecocokan, subject, issuer, flags) melewati `escapeHtml()` atau `textContent` sebelum masuk DOM. Isi PDF tidak tepercaya.

## Ubah bersamaan

| Perubahan | Tempat |
|---|---|
| Nilai token | `:root`, tabel Token di file ini |
| Warna primary atau status | Token, pasangan `-glow`/`-gradient`, `rgba()` turunan di `style.css` (focus select, hover dropzone, shadow tombol, badge), cek kontras ulang |
| Class komponen atau state baru | `index.html`/`app.js`, `style.css`, tabel Komponen, daftar State |
| Elemen interaktif baru | Hit area, focus, press, reduced motion |
| Batas ukuran berkas 20 MB | `MAX_FILE_SIZE` di `demo/server.js`, `#drag-limit` di `index.html` |
| Versi paket | Badge di `index.html` |

## Verifikasi

Jalankan `PORT=<port bebas> npm run demo`, lalu periksa di browser pada lebar desktop dan sekitar 390px: daftar schema, pilih, drop, dan hapus berkas, submit, hasil, error, urutan Tab, console, dan tidak ada scroll horizontal. `21st check demo/public` bila CLI tersedia. Laporkan state yang tidak bisa diuji; matikan server setelahnya.
