# Tugas Praktikum Desain Web A Pertemuan 9

| Informasi Praktikan | Keterangan           |
| :------------------ | :------------------- |
| **Nama**            | Haikal Putra Pratama |
| **NPM**             | 4525210106           |
| **Kelas**           | A                    |
| **Mata Kuliah**     | Desain Web           |

## Deskripsi

Project ini merupakan halaman dashboard akademik sederhana yang dibuat untuk memenuhi tugas individu. Halaman menampilkan empat kartu statistik dan tabel data mahasiswa yang berisi 10 baris.

## Teknologi

<ol>
    <li>HTML5
    <li>CSS3
    <li>Bootstrap
</ol>

## Fitur dan Komponen

<ol>
    <li>Empat statistic cards: Total Mahasiswa, Total Dosen, Mata Kuliah, dan Rata-rata IPK.
    <li>Tabel mahasiswa: berisi 10 data dengan kolom nomor, NIM, nama, program studi, semester, IPK, dan status.
    <li>Badge: menunjukkan status data seperti Aktif, Cuti, dan Nonaktif.
    <li>Button: tombol Unduh Laporan dan Lihat Semua Data sebagai elemen pelengkap tampilan.
    <li>Utility classes: menggunakan beberapa utility Bootstrap seperti py-4, mb-4, d-flex, justify-content-between, align-items-center, gap-3, dan text-secondary.
    <li>Table styling: menggunakan table-striped, table-hover, table-responsive, dan align-middle.
</ol>

## Penjelasan Perubahan Layout, Masalah, dan Solusi

<ul>
    <li>HP: kartu disusun satu kolom agar mudah dibaca. Tabel dapat digeser horizontal karena ruang layar terbatas.
    <li>Tablet: kartu berubah menjadi dua kolom sehingga informasi lebih ringkas tanpa membuat kartu terlalu sempit.
    <li>Laptop/desktop lebar: empat kartu ditampilkan sejajar dalam satu baris.
    <li>Masalah tabel pada layar kecil: jika semua kolom dipaksakan tampil sekaligus, teks dapat menjadi terlalu rapat atau halaman melebar.
    <li>Solusi: menggunakan table-responsive sehingga tabel tetap dapat diakses dengan scroll horizontal tanpa merusak lebar halaman.
</ul>

## Tampilan Output

Tampilan Desktop: <br>
<img width="1521" height="1650" alt="_C__Users_Haikal%20Putra%20Pratama_OneDrive_Documents_4525210106_HaikalPutra_Prak_DW_A_Pertemuan09_Tabel%20Data%20Mahasiswa%20(Tugas)_index html (1)" src="https://github.com/user-attachments/assets/9b998a55-c27c-4691-bd92-34bdb3de63de" />

Tampilan Tablet: <br>
<img width="1155" height="1802" alt="_C__Users_Haikal%20Putra%20Pratama_OneDrive_Documents_4525210106_HaikalPutra_Prak_DW_A_Pertemuan09_Tabel%20Data%20Mahasiswa%20(Tugas)_index html (2)" src="https://github.com/user-attachments/assets/80b498d3-1ef8-4325-b20c-07496f29483f" />

Tampilan Mobile: <br>
<img width="800" height="2930" alt="_C__Users_Haikal%20Putra%20Pratama_OneDrive_Documents_4525210106_HaikalPutra_Prak_DW_A_Pertemuan09_Tabel%20Data%20Mahasiswa%20(Tugas)_index html (3)" src="https://github.com/user-attachments/assets/a15b6339-0146-4c0e-8b66-c4094fca9d7d" />

## Penjelasan Perubahan Website Dashboard Akademik

1. **Bootstrap 5:** Menggunakan Bootstrap 5 melalui CDN untuk mempermudah pembuatan tampilan website.
2. **Statistic Cards:** Menambahkan empat kartu statistik yang menampilkan Total Mahasiswa, Mahasiswa Aktif, Mahasiswa Cuti, dan Mahasiswa Keluar.
3. **Grid System:** Menggunakan Container, Row, dan Column untuk mengatur tata letak kartu agar lebih terstruktur.
4. **Breakpoint:** Mengatur tampilan kartu agar responsif, yaitu 1 kolom pada HP, 2 kolom pada tablet, dan 4 kolom pada laptop.
5. **Tabel Data:** Menambahkan tabel berisi 10 data mahasiswa dengan informasi NIM, nama, program studi, angkatan, status, dan aksi.
6. **Table Classes:** Menggunakan `table-striped` untuk warna baris bergantian, `table-hover` untuk efek saat kursor diarahkan, dan `table-responsive` agar tabel dapat menyesuaikan layar kecil.
7. **Utility Classes:** Menggunakan class seperti `mt-4`, `mb-3`, dan `p-3` untuk mengatur jarak dan tata letak elemen.
8. **Badge dan Button:** Menambahkan badge berwarna untuk membedakan status mahasiswa serta tombol Tambah Mahasiswa dan Detail.
9. **Footer:** Menambahkan bagian footer yang berisi informasi hak cipta dan nama sistem.
