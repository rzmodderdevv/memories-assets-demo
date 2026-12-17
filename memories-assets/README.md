# Memories Assets Demo

Kumpulan aset contoh untuk menguji galeri dan UI website kenangan. Semua gambar di folder `photos/` adalah gambar dummy hasil generasi AI, bukan dokumentasi atau foto asli suatu kelas.

## Struktur

```text
memories-assets/
├── photos/
│   ├── photo-001.webp
│   ├── photo-002.webp
│   └── ...
├── gallery.json
└── README.md
```

## Menggunakan gallery.json

- `url` dan `thumbnailUrl` memakai path relatif dari file `gallery.json`.
- `width` dan `height` berisi dimensi asli masing-masing gambar.
- `visible: true` membuat item dapat ditampilkan oleh UI.
- Untuk menyembunyikan item dari galeri, ubah `visible` menjadi `false`.

Ganti gambar dummy dengan foto sebenarnya saat konten sudah siap, lalu perbarui judul, tanggal, deskripsi alt, serta dimensi di `gallery.json`. Pertahankan ID yang unik dan nama file yang sesuai dengan URL.
