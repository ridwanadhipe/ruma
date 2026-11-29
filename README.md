# Ruma

Arsip desain Ruma. Setiap desain punya halaman sendiri berisi brief tertulis dan model 3D yang bisa diputar. Halaman utama (`index.html`) menampilkan daftar semua desain.

## Struktur

```
index.html          galeri semua desain
designs.json        daftar desain yang tampil di galeri
README.md           panduan ini
_template/          salinan kosong untuk desain baru
desain/
  rm-001-rak-modular/
    index.html      halaman desain (wajib)
    referensi/      foto acuan, opsional
    dokumen/        PDF brief atau gambar kerja, opsional
```

## Penamaan

- Folder desain: `rm-` + nomor tiga digit + nama pendek. Contoh: `rm-002-meja-lipat`. Nomor tidak dipakai ulang, bahkan bila desain dibatalkan.
- File di dalamnya: `kode_jenis_versi.ekstensi`. Contoh: `rm-001_brief_v1.pdf`, `rm-001_gambar-kerja_v2.pdf`.
- Foto: `kode_referensi-nomor-keterangan.jpg`. Contoh: `rm-001_referensi-01-foto-depan.jpg`.
- Jenis yang dipakai: brief, gambar-kerja, referensi, render, rab.
- Huruf kecil, tanpa spasi atau huruf beraksen. Tanda hubung dalam satu frasa, garis bawah antar bagian.
- Revisi disimpan sebagai versi baru (v2, v3), tidak menimpa file lama.
- Pesan commit: `RM-002: tambah desain meja lipat`, `RM-001: revisi gambar kerja v2`.
- Nama folder desain menjadi bagian alamat halaman. Jangan diubah setelah tautannya dibagikan.

## Menambah desain baru

1. Salin folder `_template` ke dalam `desain/`, ganti namanya sesuai aturan (misalnya `rm-002-meja-lipat`).
2. Edit `desain/rm-002-meja-lipat/index.html`: isi `DESIGN` (termasuk `kode`) dan `buildModel`.
3. Tambahkan satu entri di `designs.json` (beri koma di antara entri):
   `{"slug": "rm-002-meja-lipat", "kode": "RM-002", "judul": "Meja lipat", "ringkasan": "Satu kalimat.", "tanggal": "2026-12-15"}`
4. Di GitHub: Add file, Upload files di tingkat paling atas repositori. Seret folder `desain` dan file `designs.json` bersamaan, lalu Commit changes.

Alamat halaman: `namapengguna.github.io/ruma/desain/rm-002-meja-lipat/`

## Meminta Claude membuatkan modelnya

> Buatkan isi `DESIGN` dan fungsi `buildModel(THREE, H)` untuk desain ini, mengikuti format di `_template/index.html`. Satuan sentimeter, alas di y = 0. Bagian yang bisa dipisah masukkan ke `explode`, dan bagian yang bergerak (laci, pintu, engsel) ke `aksi`. Dimensi yang tidak pasti tandai sebagai asumsi.

## Catatan

- Repositori publik dapat dilihat siapa saja yang menemukan alamatnya.
- Model 3D memuat three.js dari internet, jadi pembaca perlu online.
- Uji lewat alamat GitHub Pages, bukan klik ganda file.
- Folder berawalan garis bawah (`_template`) tidak tampil di situs Pages. Itu normal.
- Dimensi dan model adalah perkiraan konsep, bukan gambar kerja produksi.
