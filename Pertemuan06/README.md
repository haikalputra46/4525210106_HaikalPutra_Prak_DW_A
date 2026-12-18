# Tugas Praktikum Desain Web A Pertemuan 6

| Informasi Praktikan | Keterangan           |
| :------------------ | :------------------- |
| **Nama**            | Haikal Putra Pratama |
| **NPM**             | 4525210106           |
| **Kelas**           | A                    |
| **Mata Kuliah**     | Desain Web           |

## Studi Kasus & Permasalahan

Pada tugas ini, saya merancang sebuah antarmuka pengguna berupa **Dashboard Akademik Mahasiswa** yang berfungsi untuk menyajikan berbagai informasi akademik dalam satu halaman. Dalam rancangan awal, ditemukan beberapa kekurangan, di antaranya menu _sidebar_ yang belum terhubung secara tepat dengan bagian konten, belum tersedianya navigasi langsung menuju setiap section menggunakan _anchor link_, serta penempatan informasi statistik yang masih kurang terorganisir dan menggunakan ruang halaman secara berlebihan. Selain itu, tampilan tombol aksi pada bagian tabel akademik juga perlu diseragamkan agar memiliki pola penggunaan yang konsisten.

Untuk mengatasi kendala tersebut, dilakukan beberapa penyesuaian pada struktur dan tata letak antarmuka. Navigasi _sidebar_ diperbaiki agar setiap menu dapat mengarahkan pengguna ke bagian halaman yang sesuai dengan menerapkan navigasi internal dan efek _smooth scroll_. Panel statistik juga disusun kembali ke dalam satu wadah horizontal agar informasi penting dapat ditampilkan secara lebih ringkas dan teratur. Di samping itu, tombol aksi pada setiap bagian dashboard diselaraskan untuk menciptakan tampilan yang konsisten serta memudahkan mahasiswa dalam mengakses informasi akademik.

## Penjelasan Singkat :

Design system adalah kumpulan aturan visual yang dipakai berulang supaya tampilan konsisten. Isinya warna, tipografi, spacing, tombol, form, dan card. Semuanya saya simpan sebagai variabel CSS di bagian atas style.css, lalu didokumentasikan di design-system.html.

> Penerapan ke dashboard:<br>
>
> - Struktur tidak diubah. Di HTML hanya ada dua perubahan: tombol “Isi KRS” ditambahkan dan teks alt foto diperbaiki.<br>
> - Di CSS, nilai acak diganti token. Ukuran font seperti 13, 14, dan 17px kini mengikuti type scale. Padding dan margin mengikuti skala 4/8px, dan warna mengikuti palet.<br>
> - Hasilnya lebih konsisten dan mudah dirawat. Mengubah warna utama cukup di satu tempat. Hierarki juga lebih jelas, misalnya jam jadwal berwarna primary, header tabel diberi latar, dan ada tombol primary untuk aksi utama.

## Anotasi Fungsi Area Dashboard

- **Sidebar (Navigasi Utama)**: Berfungsi sebagai menu navigasi utama yang berisi logo portal, identitas institusi, serta beberapa tautan untuk mengakses halaman Dashboard, Jadwal Kuliah, Informasi, dan Akademik. Navigasi menggunakan metode _anchor link_ agar pengguna dapat berpindah ke bagian halaman yang dituju.

- **Topbar (Header Profil)**: Menampilkan informasi pengguna berupa salam pembuka, pesan selamat datang, foto profil mahasiswa, nama lengkap, serta keterangan peran pengguna dalam sistem.

- **Stat-Container (Panel Statistik Utama)**: Merupakan satu area yang menggabungkan empat informasi statistik akademik mahasiswa dalam susunan horizontal, yaitu Indeks Prestasi Kumulatif (IPK), total SKS yang telah ditempuh, jumlah mata kuliah, dan status keaktifan mahasiswa.

- **Jadwal Hari Ini (Section Perkuliahan)**: Menyediakan informasi mengenai jadwal perkuliahan yang berlangsung pada hari tersebut, termasuk nama kelas, waktu pelaksanaan, dan lokasi ruangan. Bagian ini juga dilengkapi tombol aksi `Lihat Semua` untuk mengakses informasi jadwal secara lengkap.

- **Pengumuman (Section Informasi)**: Berfungsi sebagai area penyampaian pemberitahuan dan informasi akademik kepada mahasiswa. Setiap pengumuman dilengkapi _badge_ sebagai penanda kategori informasi, seperti `Penting` dan `Informasi`, sehingga pengguna dapat membedakan tingkat prioritas pemberitahuan.

- **Mata Kuliah Semester Ini (Section Akademik)**: Menampilkan data mata kuliah yang sedang diikuti mahasiswa dalam bentuk tabel responsif. Informasi yang disajikan mencakup nama mata kuliah, jumlah SKS, dosen pengampu, serta status mata kuliah. Tersedia pula tombol `Lihat Semua` untuk melihat daftar mata kuliah secara lebih lengkap.

## Desain System

<img width="2172" height="1614" alt="desainsistem" src="https://github.com/user-attachments/assets/679e56c3-e9f1-405b-92b0-3dcc18af3164" />

## Ringkasan Perubahan, Masalah, dan Solusi

Dalam proses pengembangan antarmuka dashboard ini, terjadi beberapa iterasi perbaikan untuk meningkatkan *User Experience* (UX) dan kerapian visual:

### 1. Penyesuaian Navigasi Sidebar dan Aksesibilitas Halaman

- **Masalah:** Menu navigasi sidebar sebelumnya berisi item yang kurang relevan (seperti KRS, Hasil Studi, Keuangan, Pengaturan) yang belum tersedia pada struktur halaman tunggal, serta link `href="#"` yang tidak berfungsi.
- **Solusi:** Menu sidebar disesuaikan menjadi 4 bagian utama yang ada pada halaman (`#dashboard`, `#jadwal`, `#informasi`, `#akademik`). Properti `scroll-behavior: smooth` ditambahkan pada CSS untuk memberikan efek navigasi antar-bagian yang halus saat menu diklik.

### 2. Konsistensi Fitur Aksi pada Panel Utama

- **Masalah:** Panel "Jadwal Hari Ini" memiliki tombol `Lihat Semua`, sementara panel "Akademik (Mata Kuliah)" tidak memilikinya sehingga tampak tidak konsisten.
- **Solusi:** Menambahkan tombol `Lihat Semua` (`.btn-outline`) pada header panel Akademik agar memiliki hierarki tata letak dan fungsionalitas visual yang sejajar.

### 3. Restrukturisasi Grid Statistik Utama

- **Masalah:** Kartu statistik awal mulanya terpisah menjadi 4 kotak kecil terpisah. Ketika dikelompokkan ke dalam satu wadah panel, layout sempat menumpuk secara vertikal dan tidak sejajar.
- **Solusi:** Mengubah elemen `.stat-container` menjadi layout CSS Grid 4 kolom horizontal (`grid-template-columns: repeat(4, 1fr)`) di dalam satu kartu panel utuh, disertai pemberian jarak (`margin-bottom`) yang presisi terhadap panel di bawahnya.

### 4. Kerapian Penataan dan Responsivitas

- **Masalah:** Pengaturan tampilan pada layar kecil (*mobile/tablet*) berisiko merusak struktur kolom statistik.
- **Solusi:** Menerapkan *media queries* responsif yang mengubah grid 4 kolom menjadi 2 kolom pada tablet (width < 1000px) dan 1 kolom bertumpuk (*stacking*) pada mobile (width < 700px).

## Tampilan Output

**Before (Desktop):**<br>
<img width="957" height="500" alt="image" src="https://github.com/user-attachments/assets/3aa6314a-094e-4caa-8729-0d6bebb2961f" />

**After (Desktop):**<br>
<img width="958" height="500" alt="image" src="https://github.com/user-attachments/assets/35b4fb3c-a50f-4fd7-bc28-ae3c8a8724ee" />

**Before (Mobile):**<br>
<img width="800" height="4756" alt="_C__Users_Haikal%20Putra%20Pratama_Downloads_Praktikum6_Praktikum6_Contoh2_index html" src="https://github.com/user-attachments/assets/417aab91-7cad-447e-83ed-8d7c329e9b9f" />

**After (Mobile):**<br>
<img width="834" height="3710" alt="_C__Users_Haikal%20Putra%20Pratama_OneDrive_Documents_4525210106_HaikalPutra_Prak_DW_A_Pertemuan06_Contoh2%20(Tugas)_index html" src="https://github.com/user-attachments/assets/ca48c207-d005-4f04-bbf4-dcd46b7c5b37" />
