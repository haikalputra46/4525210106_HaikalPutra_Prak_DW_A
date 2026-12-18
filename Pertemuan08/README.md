# Form Pemesanan Jasa Pembuatan Website

## 1. Deskripsi Project & Struktur Folder

Aplikasi web ini merupakan formulir pemesanan jasa pembuatan website berbasis web yang dirancang menggunakan **HTML5** dan **CSS3** (desain responsif). Pengguna dapat memilih paket website, metode konsultasi, fitur yang dibutuhkan, serta mengirim deskripsi kebutuhan dan referensi desain.

```
project/
├── index.html
├── css/
│   └── style.css
└── README.md
```
## 2. Fitur & Komponen Element Form

| Komponen | Keterangan |
|---|---|
| **Input Text** | Nama Lengkap dan Nomor Telepon |
| **Input Email** | Email aktif pemesan |
| **Select (Dropdown)** | Pilihan Paket Website: Personal / Portofolio (Rp. 500.000), Bisnis / Company Profile (Rp. 1.500.000), Toko Online / E-Commerce (Rp. 3.000.000) |
| **Radio Button** | Metode Konsultasi: Offline (Tatap Muka), Online (Zoom / Google Meet), Hybrid (Online dan Offline) |
| **Checkbox** | Fitur Website yang Dibutuhkan (boleh lebih dari satu): Desain Responsif, Sistem Login dan Registrasi, Pemesanan dan Pembayaran Online, Dashboard Admin dan Manajemen Data. Ditambah checkbox Persetujuan penggunaan data |
| **Textarea** | Deskripsi dan Kebutuhan Website |
| **Upload File** | Referensi Desain Website (opsional), format `.pdf`, `.jpg`, `.jpeg`, `.png` |

**Jenis Button:**

- `submit` : Kirim Pesanan
- `reset` : Bersihkan Form

**Fitur Tampilan (CSS):**

- Variabel warna dengan CSS custom properties (`:root`)
- Layout kartu form di tengah halaman (`max-width: 780px`)
- Efek `:focus` pada input, select, dan textarea
- Responsif untuk layar ≤ 600px (padding mengecil, tombol menjadi satu kolom penuh)

## 3. Aturan Validasi Input (Form Validation Rules)

Validasi dilakukan di sisi client menggunakan atribut bawaan HTML5:

1. **Required (`required`)**
   Wajib diisi: Nama Lengkap, Email, Nomor Telepon, Pilihan Paket Website, Metode Konsultasi, Deskripsi dan Kebutuhan Website, serta checkbox Persetujuan.
2. **Panjang Karakter (`minlength` / `maxlength`)**
   - Nama Lengkap: minimal 3, maksimal 60 karakter
   - Nomor Telepon: minimal 10, maksimal 13 karakter
   - Deskripsi: minimal 30, maksimal 500 karakter
3. **Pola Regex (`pattern`) dan Tipe Input**
   - Nomor Telepon: `pattern="[0-9]{10,13}"` (hanya angka, 10-13 digit)
   - Email: `type="email"` (harus berformat email valid)
4. **Pembatasan Tipe File (`accept`)**
   - Referensi Desain: hanya menerima `.pdf`, `.jpg`, `.jpeg`, `.png`

## 4. Tabel Test Case Validasi Input (5 Skenario Input Salah)

| No | Field | Input Uji (Skenario Salah) | Hasil yang Diharapkan | Hasil Aktual | Status |
|---|---|---|---|---|---|
| 1 | Nama Lengkap | `Sa` (2 karakter) | Browser menolak submit dan menampilkan pesan bahwa karakter kurang dari batas minimal 3. | Form tertahan dan muncul tooltip bawaan browser tentang batas minimum karakter. | PASS |
| 2 | Email | `haikal.email.com` (tanpa tanda `@`) | Browser menolak submit karena format email tidak valid. | Form tidak terkirim dan muncul pesan agar mengisi alamat email dengan benar. | PASS |
| 3 | Nomor Telepon | `08123` (hanya 5 digit) | Browser menolak submit karena tidak sesuai pola 10-13 digit angka. | Form menampilkan peringatan sesuai atribut `pattern` / `minlength`. | PASS |
| 4 | Metode Konsultasi | Tidak memilih radio button mana pun | Form menolak pengiriman karena input bersifat wajib (`required`). | Browser mengarahkan fokus ke radio button dan meminta user memilih salah satu. | PASS |
| 5 | Persetujuan | Checkbox tidak dicentang | Form menahan proses kirim data. | Validasi HTML5 meminta checkbox disetujui sebelum submit. | PASS |

## Tampilan Output
### Desktop :
<img width="1896" height="2672" alt="_C__Users_Haikal%20Putra%20Pratama_OneDrive_Documents_4525210106_HaikalPutra_Prak_DW_A_Pertemuan08_Contoh%202%20(Tugas)_index html (1)" src="https://github.com/user-attachments/assets/27b4c233-d201-4250-9fb8-4cbe532a583c" />

### Mobile :
<img width="800" height="4068" alt="_C__Users_Haikal%20Putra%20Pratama_OneDrive_Documents_4525210106_HaikalPutra_Prak_DW_A_Pertemuan08_Contoh%202%20(Tugas)_index html (2)" src="https://github.com/user-attachments/assets/cfe815a5-ba66-4ff1-9ca0-d0524f8bb424" />

## 5. Masalah, Evaluasi Perubahan, dan Solusi

- **Masalah 1:** Nomor telepon dengan pola `[0-9]{10}` dan `maxlength="10"` hanya menerima tepat 10 digit, sehingga pengguna dengan nomor 11-13 digit tidak bisa mengisi.<br>
  **Solusi:** Menggunakan `pattern="[0-9]{10,13}"`, `minlength="10"`, dan `maxlength="13"` agar mendukung variasi panjang nomor seluler di Indonesia.

- **Masalah 2:** Form awal masih memakai konteks lain (pendaftaran/lamaran), sehingga ada atribut dan nilai yang tidak sesuai dengan tema jasa pembuatan website (misalnya `action="/proses-lamaran"`, `value="frontend"`, `name="keahlian[]"`).<br>
  **Solusi:** Menyesuaikan nama dan nilai atribut dengan konteks pemesanan, misalnya `action="/proses-pesanan"`, `value="personal" / "bisnis" / "ecommerce"`, dan `name="fitur[]"`.

- **Masalah 3:** Nilai radio `Metode Konsultasi` tidak cocok dengan labelnya (`onsite` untuk Offline, `hybrid` untuk Online, `remote` untuk Hybrid).<br>
  **Solusi:** Mengubah nilainya menjadi `offline`, `online`, dan `hybrid` agar data yang diterima server sesuai pilihan pengguna.


> Pengiriman data ke server memerlukan backend yang menangani endpoint pada atribut `action` form.
