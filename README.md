# Web Compiler Pro Max

Web Compiler Pro Max adalah editor dan compiler berbasis web untuk menjalankan serta mengelola beberapa bahasa pemrograman dari satu halaman.

Live Demo
https://bahrizalmulyawan.github.io/WebCompiler/index.html

## Fitur

- Editor HTML, CSS, dan JavaScript dengan live preview.
- Editor Python menggunakan runtime Pyodide.
- Kompilasi WAT ke WebAssembly menggunakan WABT.
- Menjalankan modul WebAssembly.
- Import file proyek.
- Export proyek ke ZIP.
- Penyimpanan proyek di browser menggunakan `localStorage`.
- Dark Mode dan Light Mode dengan tampilan konsisten.

## Cara Menjalankan

1. Unduh atau clone repository ini.
2. Buka `index.html` di browser modern.
3. Pastikan koneksi internet tersedia agar library CDN dan runtime Python dapat dimuat.

## Struktur Proyek

```text
.
├── README.md
└── index.html
```

## Teknologi

- HTML, CSS, dan JavaScript
- CodeMirror 5
- Pyodide
- WABT
- JSZip

## Catatan

Library dan runtime eksternal dimuat melalui CDN, sehingga beberapa fitur memerlukan koneksi internet.
