# Pengumpulan Tugas Praktikum Desain Web A

## Tampilan Output

<img width="959" height="563" alt="image" src="https://github.com/user-attachments/assets/543af919-1515-4559-afc2-0e65f3283b6e" />
<img width="959" height="565" alt="image" src="https://github.com/user-attachments/assets/43ec00d7-dc07-43e2-80f0-1b6f82ab43c9" />
<img width="959" height="564" alt="image" src="https://github.com/user-attachments/assets/abc4ae72-ead5-480e-a1a6-0ce4b0eb1618" />

## Ringkasan perubahan, masalah, dan solusi

Penerapan Box Model & Reusable Class: Menggunakan class .card secara berulang untuk 3 elemen project yang berbeda di dalam file HTML. Pada file CSS, box model diterapkan menggunakan properti padding, border, border-radius, dan box-sizing: border-box agar lebar elemen terhitung dengan akurat. Desain Responsif (Media Query): Menambahkan aturan @media (max-width: 768px) pada CSS. Ketika ukuran layar perangkat mengecil di bawah 768px (seperti tablet atau smartphone), tata letak card yang awalnya berderet horizontal otomatis berubah menjadi vertikal 1 kolom (flex-direction: column) dengan lebar 90%. Elemen Semantik HTML5: Menggunakan tag semantik standar seperti `<header>`, `<nav>`, `<section>`, `<main>`, dan `<footer>` untuk mengorganisasi konten halaman web agar lebih terstruktur dan mudah dibaca oleh mesin pencari maupun peramban.

| No. | Permasalahan                                                                                                                                                                                                                              | Solusi Perbaikan                                                                                                                                                                                             |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | **Penempatan Selector CSS Belum Tepat**<br>Pengaturan `.card { width: 90%; }` sebelumnya ditulis di luar kondisi `@media`, sehingga berdampak pada tampilan _card_ di perangkat desktop yang seharusnya tidak mengalami perubahan ukuran. | Memasukkan aturan `.card { width: 90%; }` ke dalam blok `@media (max-width: 768px)` agar pengaturan tersebut hanya diterapkan ketika halaman dibuka melalui perangkat dengan ukuran layar kecil atau mobile. |
