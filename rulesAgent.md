Struktur Folder Minimal & Rapi
portfolio/
├── index.html
├── css/
│   ├── base.css
│   ├── layout.css
│   ├── components.css
│   └── utilities.css
├── assets/
│   ├── images/
│   └── fonts/
├── favicons/
└── README.md


• base.css: reset dan styling dasar typography.
• layout.css: grid, positioning, container, header/footer layout.
• components.css: class reusable seperti card, button, nav.
• utilities.css: helper classes (margin-padding, text-center, dll).

📄 Aturan HTML
Struktur Dokumen

Gunakan <!DOCTYPE html> dan bahasa (lang="id") di <html>.

Sertakan <meta charset> dan <meta name="viewport"> untuk responsivitas.

Gunakan elemen semantik: <header>, <main>, <section>, <nav>, <footer>.

Setiap halaman memiliki <title> dan <meta name="description">.

Sertakan link ke CSS eksternal di <head>.

Semua resource harus punya alt text untuk aksesibilitas.

Hindari inline style (CSS harus di file .css).

Gunakan nama kelas yang deskriptif (mis. .btn-primary, .section-portfolio).

🎨 Aturan CSS
Penamaan & Struktur

Gunakan metodologi penamaan seperti BEM (Block Element Modifier).

Hindari penggunaan !important.

Gunakan CSS custom properties (--primary-color, dsb.) untuk tema warna.

Group properti secara logis:

Layout (display, position)

Box model (margin, padding, border)

Typography (font-size, font-weight)

Visual (color, background)

Pisahkan styles global dan component-specific.

Gunakan Flexbox atau CSS Grid untuk layout modern.

Sertakan media queries untuk responsivitas.

📱 Responsivitas

Mulai dengan mobile-first (@media (min-width: ...)).

Gunakan satu breakpoint dasar untuk tablet & desktop.

Skala font dan layout supaya tetap mudah dibaca di layar kecil.

Pastikan navbar, gambar, dan grid proyek adaptif di semua ukuran layar.

♿ Aksesibilitas

Semua gambar harus punya alt="".

Pastikan kontras warna teks cukup tinggi.

Gunakan elemen tombol <button> untuk aksi klik.

Fokus outline terlihat saat tabbing dari keyboard.

🧹 Kebersihan Kode

Tidak ada komentar TODO: atau kode yang tidak terpakai.

Tidak ada dead code di CSS.

Nama file dan folder konsisten lowercase dan tanpa spasi.

Indentasi konsisten (mis. 2 spasi).

File CSS di-minify untuk produksi bila sudah selesai.

🏷️ Standar Konten Portfolio

Hero / Banner: nama + profesi/pitch singkat.

Tentang Saya: ringkas & relevan.

Proyek: setidaknya 3–6 item dengan gambar & deskripsi.

Skill: list kemampuan dengan ikon atau tag visual.

Kontak: email, LinkedIn, GitHub atau form kontak.

📌 Checklist Pre-Deployment

☑️ HTML valid (melalui W3C validator)
☑️ CSS tidak error (linting)
☑️ Responsif di mobile & desktop
☑️ Gambar di-optimasi (size kecil tanpa pecah)
☑️ Favicon & meta tag SEO dasar