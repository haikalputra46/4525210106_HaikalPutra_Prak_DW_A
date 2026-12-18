# Tugas Praktikum Desain Web A Pertemuan 7

| Informasi Praktikan | Keterangan           |
| :------------------ | :------------------- |
| **Nama**            | Haikal Putra Pratama |
| **NPM**             | 4525210106           |
| **Kelas**           | A                    |
| **Mata Kuliah**     | Desain Web           |

**Skenario Input Salah:**<br>
<img width="386" height="503" alt="Screenshot 2026-11-02 234713" src="https://github.com/user-attachments/assets/6d87b5a0-eadb-4a88-894b-666a8bf70612" />
<img width="545" height="124" alt="Screenshot 2026-11-02 234818" src="https://github.com/user-attachments/assets/956e1b9a-6525-4b79-88fc-17e0afd5fcb4" />
<img width="539" height="119" alt="Screenshot 2026-11-02 235012" src="https://github.com/user-attachments/assets/f349cf6e-0de9-4e11-ad8e-cc0b490d2d63" />
<img width="251" height="59" alt="Screenshot 2026-11-02 235028" src="https://github.com/user-attachments/assets/6560fc45-76c9-48c1-bcb7-cbe06309473b" />
<img width="473" height="451" alt="Screenshot 2026-11-02 235221" src="https://github.com/user-attachments/assets/017b3244-2145-425e-98a0-86f1b128f5de" />
<img width="481" height="377" alt="Screenshot 2026-11-02 235229" src="https://github.com/user-attachments/assets/fa0ef0ae-af70-4895-a9ff-be5f6bf6144b" />

**Tampilan Desktop:**<br>
<img width="473" height="451" alt="Screenshot 2026-11-02 235221" src="https://github.com/user-attachments/assets/5453d783-2ce8-4b13-989b-591fc90f7fd0" />
<img width="481" height="377" alt="Screenshot 2026-11-02 235229" src="https://github.com/user-attachments/assets/c5f654a1-f553-4144-bbb0-1af789ed918c" />

**Tampilan Mobile:**<br>
<img width="800" height="3034" alt="_C__Users_Haikal%20Putra%20Pratama_Downloads_Form-Pendaftaran-Mahasiswa-Method-POST_Form-Pendaftaran-Mahasiswa-Method-POST_index html" src="https://github.com/user-attachments/assets/0896d8a0-6900-4525-89fa-b277d02f35b1" />

# Analisis Masalah Validasi Input dan Solusi

Pada pengujian formulir pendaftaran event, ditemukan beberapa kesalahan input yang menyebabkan data tidak dapat dikirim. Kesalahan tersebut meliputi kolom wajib yang belum diisi, format data yang tidak sesuai ketentuan, pilihan yang belum ditentukan, serta file bukti pembayaran yang tidak memenuhi persyaratan.

### Masalah 1: Kolom Nama Lengkap Tidak Diisi

- **Deskripsi:** Pengguna membiarkan kolom Nama Lengkap kosong sehingga sistem menampilkan pesan "Nama wajib diisi". Nama lengkap merupakan informasi wajib yang harus dimasukkan sebelum formulir dikirim.
- **Solusi:** Menambahkan atribut `required` pada input nama agar pengguna wajib mengisi kolom tersebut. Atribut `minlength="3"` dan `maxlength="50"` juga dapat digunakan untuk membatasi jumlah karakter nama.

### Masalah 2: Format Email Tidak Valid

- **Deskripsi:** Pengguna memasukkan alamat email `yanto.com` yang tidak memiliki tanda `@` dan nama pengguna email. Akibatnya, browser mendeteksi bahwa format email tidak sesuai.
- **Solusi:** Menggunakan atribut `type="email"` agar browser memeriksa struktur alamat email. Atribut `required` juga ditambahkan agar kolom tidak boleh kosong. Jika diperlukan, gunakan `pattern` untuk memperketat format email.

### Masalah 3: Format Nomor HP Tidak Sesuai Standar

- **Deskripsi:** Pengguna memasukkan nomor `123abc` yang mengandung huruf dan tidak diawali angka 08. Selain itu, jumlah digitnya tidak memenuhi ketentuan nomor telepon Indonesia.
- **Solusi:** Menggunakan atribut `pattern="08[0-9]{8,11}"` agar nomor selalu diawali 08 dan memiliki panjang 10–13 digit angka. Atribut `inputmode="numeric"` juga ditambahkan agar keyboard HP menampilkan angka.

### Masalah 4: Jenis Peserta Belum Dipilih

- **Deskripsi:** Pengguna tidak memilih salah satu pilihan jenis peserta, yaitu Mahasiswa, Umum, atau Alumni. Akibatnya, sistem menampilkan pesan "Pilih salah satu jenis peserta".
- **Solusi:** Menambahkan atribut `required` pada salah satu input radio dalam satu kelompok pilihan. Dengan demikian, pengguna wajib memilih salah satu jenis peserta sebelum mengirim formulir.

### Masalah 5: Kota Asal Belum Dipilih

- **Deskripsi:** Pengguna masih membiarkan pilihan kota berada pada opsi awal "-- Pilih Kota --". Karena belum memilih kota yang tersedia, sistem menampilkan pesan "Pilih kota asal".
- **Solusi:** Menambahkan atribut `required` pada elemen `select` dan memberikan nilai kosong (`value=""`) pada opsi pertama agar pilihan awal tidak dianggap sebagai jawaban yang valid.

### Masalah 6: Sesi yang Diikuti Belum Dipilih

- **Deskripsi:** Pengguna tidak mencentang satu pun pilihan sesi, yaitu Workshop AI, Workshop Web, dan Talkshow Keamanan Siber. Padahal, formulir mewajibkan peserta memilih minimal satu sesi.
- **Solusi:** Menggunakan validasi JavaScript untuk memastikan minimal satu checkbox dipilih sebelum formulir dikirim. Hal ini diperlukan karena atribut `required` pada beberapa checkbox dalam satu kelompok dapat mewajibkan semua pilihan tersebut dicentang.

### Masalah 7: Alasan Mengikuti Event Terlalu Pendek

- **Deskripsi:** Pengguna hanya memasukkan alasan "Mau ikut aja" dengan jumlah 12 karakter. Sementara itu, sistem menetapkan batas minimal 20 karakter sehingga input dianggap belum memenuhi ketentuan.
- **Solusi:** Menambahkan atribut `minlength="20"` dan `maxlength="300"` pada textarea agar alasan yang dimasukkan memiliki panjang minimal 20 dan maksimal 300 karakter. Pengguna perlu memberikan alasan yang lebih jelas dan lengkap.

### Masalah 8: Format File Bukti Pembayaran Tidak Sesuai

- **Deskripsi:** Pengguna mengunggah file `Prak07_Basdat_B_4525210106_Haikal Putra Pratama.docx`. File tersebut menggunakan format DOCX, sedangkan sistem hanya menerima format JPG, PNG, atau PDF.
- **Solusi:** Menggunakan atribut `accept=".jpg,.jpeg,.png,.pdf"` pada input file agar pengguna diarahkan memilih format yang diperbolehkan. Validasi tambahan juga perlu dilakukan pada sisi server untuk memastikan tipe file benar-benar sesuai.

### Masalah 9: Ukuran File Bukti Pembayaran Melebihi Batas

- **Deskripsi:** Pengguna mengunggah file PDF bernama `Tugas KomDat Versi Google Colab (4525210106_Haikal Putra Pratama).pdf` yang ukurannya melebihi batas maksimal 2 MB. Akibatnya, sistem menampilkan pesan "Ukuran file maksimal 2 MB".
- **Solusi:** Menambahkan validasi JavaScript menggunakan properti `file.size` untuk memeriksa ukuran file sebelum formulir dikirim. Jika ukuran file melebihi `2 * 1024 * 1024` byte, sistem akan menampilkan pesan kesalahan dan meminta pengguna mengunggah file yang lebih kecil.

### Masalah 10: Pernyataan Persetujuan Belum Dicentang

- **Deskripsi:** Pengguna belum mencentang kotak pernyataan "Saya menyatakan data di atas benar". Padahal, persetujuan tersebut merupakan salah satu syarat wajib dalam proses pendaftaran.
- **Solusi:** Menambahkan atribut `required` pada input checkbox persetujuan agar pengguna wajib mencentangnya sebelum formulir dapat dikirim. Dengan demikian, sistem dapat memastikan bahwa pengguna telah menyetujui pernyataan yang diberikan.

---

### Kesimpulan

Berdasarkan hasil pengujian, kesalahan input terjadi karena data yang dimasukkan belum memenuhi aturan validasi yang telah ditentukan. Penerapan validasi HTML5, JavaScript, dan pemeriksaan pada sisi server diperlukan untuk memastikan setiap data yang dikirim sesuai dengan ketentuan. Dengan adanya validasi tersebut, kesalahan pengisian dapat dikurangi dan kualitas data pendaftaran menjadi lebih terjamin.
