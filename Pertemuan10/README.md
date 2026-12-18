# Tugas Praktikum Desain Web A Pertemuan 9

| Informasi Praktikan | Keterangan           |
| :------------------ | :------------------- |
| **Nama**            | Haikal Putra Pratama |
| **NPM**             | 4525210106           |
| **Kelas**           | A                    |
| **Mata Kuliah**     | Desain Web           |

Tampilan Desktop:<br>
<img width="1896" height="2988" alt="Tampilan Desktop" src="https://github.com/user-attachments/assets/e6fe6584-a7ae-4620-9fe0-b35f79e565eb" />

Tampilan Mobile:<br>
<img width="824" height="7112" alt="Tampilan Mobile" src="https://github.com/user-attachments/assets/f7760d44-827c-4a0c-b836-d597238ec338" />

---

## Masalah

Website _before_ adalah halaman **Program Studi Teknik Informatika** dengan tema biru kampus. Tugas ini meminta halaman tersebut diubah menjadi website **promo kafe**, sehingga ada dua masalah:

1. **Konten tidak relevan.** Nama website, menu, judul, kartu kompetensi, fasilitas kampus, dan footer masih bertema akademik.
2. **Identitas visual tidak sesuai.** Warna biru tua `#164b7a` memberi kesan institusional, bukan kafe atau makanan.

## Solusi

1. Mengganti seluruh konten HTML dan gambar agar bertema promo kafe.
2. Mengganti warna brand pada CSS. Karena CSS memakai _design tokens_ (CSS variable di `:root`), warna cukup diubah di satu tempat dan otomatis berlaku pada navbar, tombol, label section, nomor kartu, dan footer.

## Perubahan dari Before ke After

### 1. Perubahan HTML (`index.html`)

| Bagian                   | Before                                                         | After                               |
| :----------------------- | :------------------------------------------------------------- | :---------------------------------- |
| Nama website             | Teknik Informatika                                             | Nama kafe                           |
| Menu navigasi            | Beranda, Tentang, Fasilitas, Kontak                            | Menu disesuaikan dengan konten kafe |
| Judul dan deskripsi hero | Kompetensi digital program sarjana                             | Judul dan deskripsi promo kafe      |
| Section Tentang          | Informasi program studi                                        | Informasi promo kafe                |
| Card kompetensi          | Web Development, Software Development, Data & Technology       | Card promo                          |
| Section Fasilitas        | Fasilitas kampus (laboratorium, ruang kelas, ruang kolaborasi) | Produk makanan dan minuman          |
| Footer                   | Hak cipta Program Studi Teknik Informatika                     | Informasi footer kafe               |

### 2. Perubahan CSS (`style.css`)

Hanya dua variable warna yang diubah, bagian lain identik.

| Variable               | Before               | After                 | Dipakai pada                                                      |
| :--------------------- | :------------------- | :-------------------- | :---------------------------------------------------------------- |
| `--brand-primary`      | `#164b7a` (biru)     | `#ff0000` (merah)     | Navbar, tombol, label section, kotak nomor, border tombol outline |
| `--brand-primary-dark` | `#0d3457` (biru tua) | `#ac1111` (merah tua) | Hover tombol, teks badge, footer                                  |

Layout, spacing, efek hover card, dan _breakpoint_ responsif tidak diubah, sehingga struktur dan responsivitas tetap sama seperti sebelumnya.

### 3. Penambahan Gambar

- `hero.jpg`
- `kentang.jpg`
- `kopisusu.jpg`
- `waffle.jpg`
