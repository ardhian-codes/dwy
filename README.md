# December, With You — A Little World Made by Ian for Aza

Website personal romantis eksklusif yang dirancang khusus oleh Ian untuk menyambut bulan Desember 2026 bersama Aza. Menggunakan layout scrapbook editorial dengan keterangan foto *"moment yang aku suka"*, lagu pembuka **Panasea**, serta terhubung secara real-time dengan Firebase Realtime Database.

---

## 🌟 Fitur Utama

- **Scrapbook Editorial Layout:** Mengadopsi struktur komposisi grid berlapis ala scrapbook editorial (seperti referensi visual pilihanmu) tanpa mengubah palet warna original maupun animasi.
- **Keterangan Foto & Chat Momen:** Setiap foto memuat keterangan pendek bertuliskan *"moment yang aku suka"* dan menonjolkan momen chat *"i love you every day, every hour..."*.
- **Playlist Lagu:** Lagu pembuka utama adalah **Panasea**, lengkap dengan judul dan penyanyi yang rapi.
- **Dual Account System (Role-Based Authentication):**
  - **Ian (Administrator - `debugK.id` / `iloveyouaza`):** Mengelola surat utama, galeri foto, dan membaca surat masuk dari Aza.
  - **Aza (Recipient - `GembrotL.id` / `iloveyouian`):** Membaca surat utama, menikmati playlist musik vinil, melihat kenangan, dan mengirim surat rahasia langsung ke Ian.
- **Real-Time Cloud Sync:** Didukung oleh Firebase Realtime Database (`https://december-with-you-default-rtdb.firebaseio.com/`).

---

## 🚀 Panduan Instalasi & Penggunaan

1. **Simpan File:** Buat file bernama `index.html` dan paste seluruh kode di atas ke dalamnya.
2. **Menjalankan Website:** 
   - Cukup klik dua kali pada file `index.html` untuk membukanya langsung di browser (Chrome, Safari, Edge).
   - Atau gunakan ekstensi **Live Server** di Visual Studio Code.
3. **Autentikasi Akun:**
   - **Akun Ian (Admin):**
     - Username: `debugK.id`
     - Password: `iloveyouaza`
   - **Akun Aza (Recipient):**
     - Username: `GembrotL.id`
     - Password: `iloveyouian`

---

## 🔥 Konfigurasi Firebase Realtime Database
Proyek ini sudah dikonfigurasi menggunakan URL database Anda:
`https://december-with-you-default-rtdb.firebaseio.com/`
