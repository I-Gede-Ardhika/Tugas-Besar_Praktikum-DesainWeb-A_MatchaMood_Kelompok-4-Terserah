# MatchaMood

**Katalog & Pemesanan Minuman Matcha Kekinian**

Tugas Besar — Kelompok 4 "Terserah" — Tema 4: MatchaMood

---

## Anggota Kelompok

| Nama | NPM |
| ---- | --- |
| Nabil Zidane | 4525210144 |
| Nabil Nugraha | 4525210052|
| Karel Abimanyu Ahpandi | 4525210031 |
| Khairul Adam Efendi | 4525210035 |
| I Gede Ardhika Arimbawa Tangkas | 4525210080 |
---

## Deskripsi Proyek

MatchaMood adalah website satu halaman (*single page*) untuk katalog dan pemesanan minuman matcha kekinian. Pengunjung dapat melihat enam menu andalan, membaca keunggulan produk, memahami alur pemesanan, lalu mengisi formulir pemesanan secara online.

Website dibuat dengan HTML, CSS eksternal, dan framework Bootstrap 5, serta sedikit JavaScript untuk interaksi modal dan validasi formulir.

## Link Wireframe dan Mockup
https://www.figma.com/design/TaRAF2nu2MzBeBbafqKT6H/Untitled?node-id=0-1&t=AaIv7Z3Vb4GkTkCw-1

## Teknologi yang Digunakan

| Teknologi | Keterangan |
| --------- | ---------- |
| HTML5 | Struktur halaman dengan elemen semantik (`header`, `main`, `section`, `article`, `footer`) |
| CSS3 (`CSS/style.css`) | Styling kustom, variabel warna, dan media query responsif |
| Bootstrap 5.3.3 (CDN) | Grid, navbar, card, badge, alert, modal, dan komponen form |
| Google Fonts | *Fredoka* untuk judul, *DM Sans* untuk teks isi |
| JavaScript | Pengisian modal otomatis, validasi form, dan alert sukses |

## Struktur Folder

```
Tubes MatchaMood/
├── index.html
├── CSS/
│   └── style.css
└── images/
    ├── img1.jpeg
    ├── strowberi.png
    ├── Matcha Coconut Cloud 1.png
    ├── claouds.png
    ├── honkir.png
    ├── borwn.png
    └── barista.png
```

## Cara Menjalankan

1. Ekstrak file `Tubes_MatchaMood.zip`.
2. Buka folder `Tubes MatchaMood`.
3. Buka `index.html` di browser (Chrome, Firefox, Edge, dan sejenisnya).
4. Pastikan perangkat terhubung ke internet agar Bootstrap dan Google Fonts dapat dimuat dari CDN.

## Bagian Halaman

| Bagian | ID | Isi |
| ------ | -- | --- |
| Navbar | — | Menu navigasi tetap di atas (*fixed-top*), tombol "Pesan Sekarang", dan menu *hamburger* pada layar kecil |
| Hero | `#beranda` | Judul utama, deskripsi singkat, tombol "Lihat Menu" dan "Cara Pesan", gambar utama, serta badge rating |
| Promo | — | Alert promo November: gratis upgrade ukuran Large untuk pembelian 2 minuman |
| Menu | `#menu` | Katalog 6 card minuman berisi gambar, badge label, deskripsi, harga, dan tombol Pesan |
| Keunggulan | `#keunggulan` | Gambar barista dan empat alasan memilih MatchaMood |
| Cara Pesan | `#cara-pesan` | Empat langkah pemesanan dalam daftar bernomor |
| Form Pemesanan | `#pesan` | Formulir pemesanan dengan validasi |
| Footer | — | Jam buka, kontak (email, Instagram, alamat), dan hak cipta |

## Daftar Menu

| Menu | Label | Harga |
| ---- | ----- | ----- |
| Iced Matcha Latte | Best Seller | Rp 28.000 |
| Strawberry Matcha | Viral | Rp 32.000 |
| Coconut Matcha | Segar | Rp 30.000 |
| Matcha Cloud | Creamy | Rp 35.000 |
| Matcha Hojicha Swirl | Baru | Rp 34.000 |
| Matcha Brown Sugar Boba | Favorit | Rp 33.000 |

## Fitur Utama

### 1. Modal Konfirmasi Pilihan
Tombol **Pesan** pada setiap card membuka modal Bootstrap. Nama dan harga minuman terisi otomatis sesuai card yang diklik. Tombol **Lanjut Isi Form** menutup modal, mengisi dropdown minuman pada formulir, menggulir halaman ke formulir, lalu memfokuskan kolom nama.

### 2. Formulir Pemesanan dan Validasi
Kolom pada formulir:

| Kolom | Tipe | Aturan |
| ----- | ---- | ------ |
| Nama lengkap | teks | Wajib, minimal 3 karakter |
| Email | email | Wajib, format email valid |
| Pilih minuman | dropdown | Wajib dipilih |
| Jumlah | angka | Wajib, 1 sampai 20 |
| Ukuran | radio | Wajib: Regular (360 ml) atau Large (500 ml, +Rp 5.000) |
| Topping tambahan | checkbox | Opsional: Boba, Krim keju, Jelly |
| Catatan | textarea | Opsional |
| Konfirmasi data | checkbox | Wajib dicentang |

Validasi memakai HTML5 (`checkValidity`) dan kelas `was-validated` Bootstrap. Jika ada kolom yang belum valid, pesan kesalahan ditampilkan. Jika semua valid, muncul alert sukses, formulir direset, dan halaman menggulir ke bagian formulir.

### 3. Desain Responsif
Tata letak memakai grid Bootstrap (`col-12 col-sm-6 col-lg-4` pada card menu). CSS kustom menambahkan media query pada lebar 991.98px, 575.98px, dan 359.98px agar tampilan tetap nyaman di tablet dan ponsel.

### 4. Aksesibilitas
- Atribut `alt` deskriptif pada semua gambar.
- `aria-label` pada tombol navigasi, tombol tutup modal, dan area promo.
- Label terhubung ke input (`for` dan `id`) serta `fieldset` dan `legend` untuk grup radio dan checkbox.
- Gaya `:focus-visible` yang jelas.
- Dukungan `prefers-reduced-motion` untuk pengguna yang mengurangi animasi.

## Desain Visual

**Palet warna** (variabel CSS pada `:root`):

| Variabel | Kode | Kegunaan |
| -------- | ---- | -------- |
| `--matcha` | `#6B9A3A` | Hijau matcha |
| `--matcha-dark` | `#4A7226` | Hijau matcha tua (tautan, hover) |
| `--forest` | `#1E3A28` | Hijau hutan (tombol, judul) |
| `--pistachio` | `#EAF3D6` | Hijau pistachio (latar lembut) |
| `--mint-white` | `#F8FBF2` | Putih kehijauan |
| `--berry` | `#F0688A` | Merah muda stroberi (aksen) |
| `--ink` | `#22301F` | Warna teks |
| `--muted` | `#5F6F5A` | Teks sekunder |

**Font:** Fredoka (judul) dan DM Sans (teks isi).

## Catatan
- Bootstrap dan Google Fonts dimuat lewat CDN sehingga membutuhkan koneksi internet.