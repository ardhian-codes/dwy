# December, With You — A Little World Made by Ian for Aza

Website personal romantis eksklusif yang dirancang khusus oleh Ian untuk menyambut bulan Desember 2026 bersama Aza, terintegrasi secara real-time dengan Firebase Realtime Database.

---

## 🌟 Fitur Utama

- **Hybrid Vintage Scrapboard & Editorial Design:** Menggunakan palet warna Midnight Blue, Denim Blue, Powder Blue, Vintage Cream, dan Wine Red.
- **Mobile-First Responsive:** Dioptimalkan secara penuh untuk kenyamanan akses melalui smartphone Android maupun iOS.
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

Pastikan aturan keamanan (*Database Rules*) di konsol Firebase Anda diset agar dapat membaca dan menulis dengan lancar saat pengujian:
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
