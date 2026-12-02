# December, With You.

**A Little World Made by Ian, Dedicated to Aza.**

Website personal untuk menyambut Desember 2026. Satu file `index.html` (HTML + CSS + JavaScript + foto + lagu) yang di-host di GitHub Pages. Backend memakai **Firebase Authentication** dan **Firebase Realtime Database**.

> README ini menggantikan versi lama yang memakai Supabase. Versi Supabase tidak dipakai lagi.

## Isi repo

```
index.html               seluruh website (login, tampilan Aza, dashboard Ian, foto & lagu bawaan)
database.rules.json      Rules database (WAJIB dipasang, lihat langkah 2)
README.md                panduan ini
```

Tidak ada folder `css/` atau `js/`. Ukuran `index.html` sekitar 10 MB karena foto dan lagu ikut tertanam.

## Cara kerja singkat

- **Dua akun**, dibedakan lewat UID Firebase (bukan lewat password di kode):
  - Ian (creator): `debugk@dwy.com`
  - Aza (penerima): `gembrotl@dwy.com`
- **Login** bisa memakai email, atau username `debugK.id` / `GembrotL.id` (otomatis diubah menjadi `debugk@dwy.com` / `gembrotl@dwy.com`).
- **Dua tampilan**: Aza mendapat dunia kecil bertema navy dan cream (menu bawah). Ian mendapat dashboard (menu atas yang bisa digeser).
- **Hak akses dijaga oleh Rules database**, bukan oleh tombol yang disembunyikan di frontend.

## Setup (sekali saja)

### 1. Authentication

Firebase Console → **Authentication → Sign-in method** → aktifkan **Email/Password**.
Dua akun harus sudah ada di tab **Users**. UID di `index.html` harus sama dengan UID akun di tab itu:

| Akun | UID |
|---|---|
| Ian `debugk@dwy.com` | `dYpvvLLjJAOeHGj2soY2nIf1iBG2` |
| Aza `gembrotl@dwy.com` | `rvmycHYzPKeytXN5NOwX7e83FMB2` |

Password **tidak** ditulis di file mana pun. Atur dan simpan di Firebase Console, dan jangan membagikannya lewat chat.

### 2. Rules database (wajib)

Firebase Console → **Realtime Database → Rules** → tempel seluruh isi `database.rules.json` → **Publish**.

Tanpa langkah ini database bisa terbuka untuk siapa saja (mode test) atau tertutup total. Rules ini mengatur:

| Data | Ian | Aza |
|---|---|---|
| `letters` (surat) | baca dan tulis semua | hanya baca yang *published* |
| `surprises` (pesan rahasia) | baca dan tulis semua | hanya baca yang *aktif* |
| `memories`, `songs`, `reasons` | baca dan tulis | hanya baca |
| `inbox` (surat Aza ke Ian) | baca, tandai dibaca, hapus | hanya **menulis surat baru**; tidak bisa membaca apa pun |
| `capsule/meta` (judul, waktu buka) | baca dan tulis | baca |
| `capsule/body` (isi surat) | baca dan tulis | baca **hanya setelah** jam server melewati `opens_at` |

Dengan begitu isi time capsule tidak pernah sampai ke HP Aza sebelum waktunya, walaupun jam HP-nya diubah.

### 3. Domain

Firebase Console → **Authentication → Settings → Authorized domains** → pastikan `ardhian-codes.github.io` ada.

### 4. Deploy ke GitHub Pages

1. Taruh `index.html` (dan opsional `README.md`, `database.rules.json`) di **root** repository.
2. Repository → **Settings → Pages** → *Deploy from a branch* → branch `main`, folder `/ (root)`.
3. Tunggu 1 sampai 2 menit sampai deploy selesai (cek tab **Actions**), lalu buka `https://ardhian-codes.github.io/NAMA-REPO/`.
4. Kalau tampilan tidak berubah setelah update, buka di tab Incognito atau hapus cache.

Upload lewat HP: gunakan **Add file → Upload files** untuk `index.html`. Untuk file besar (10 MB) cukup stabil, tapi pastikan koneksi tidak putus.

## Isi website

### Sisi Aza

| Menu | Isi |
|---|---|
| Home | foto utama, judul, kutipan, countdown ke 31 Desember 2026, pesan singkat Ian |
| Awal | timeline: 17 Nov 2026 (The Day We Met) dan 1 Des 2026 (A New Chapter Begins) |
| Surat | surat dari Ian dengan efek mengetik (bisa dilewati) dan tombol kembali |
| Foto | galeri polaroid; tap untuk memperbesar; **hanya satu caption**: "i love you setiap hari" |
| Musik | player vinyl (play, pause, next, previous, progress, durasi); tidak pernah autoplay |
| Lainnya | Ten Reasons, Secret Corner (love note acak, tangkap hati, bintang tersembunyi), Until December Ends (time capsule), A Letter Back to Ian |

Lagu bawaan: Kita ke Sana (Hindia), Setengah Lima (Sore), Panasea (rumahsakit), Kekal (Nadin Amizah). Foto bawaan: 4 foto.

### Dashboard Ian

Overview · Letters · Memories · Music · Reasons · Secrets · Aza's Inbox · Time Capsule · Settings

- **Letters**: tambah, edit, hapus, publish/unpublish. Kalau belum ada surat yang dipublikasikan, Aza melihat surat bawaan.
- **Memories**: upload foto dari HP (otomatis dikecilkan ke maksimal 1000 px lalu disimpan di database) atau tempel URL foto. Foto tambahan tampil setelah 4 foto bawaan, tanpa caption.
- **Music**: tambah lagu lewat **URL** file mp3 (file audio tidak diunggah ke database).
- **Reasons / Secrets**: tambah, edit, hapus, atur urutan lewat kolom *Urutan*. Kalau kosong, Aza melihat isi bawaan.
- **Aza's Inbox**: baca surat, tandai dibaca/belum dibaca, hapus. Surat baru memunculkan notifikasi langsung saat dashboard terbuka.
- **Time Capsule**: tulis surat dan atur waktu buka (bawaan: 31 Desember 2026 pukul 00.00 WIB). Sebelum disimpan, Aza hanya melihat amplop tertutup dan countdown.
- **Settings**: ganti password (jika diminta, keluar dan login ulang dulu).

## Mengelola konten

| Mau apa | Caranya |
|---|---|
| Ganti foto/lagu **bawaan** | Perlu mengubah `index.html` (atau minta dibuatkan ulang). Media bawaan tertanam di bagian bawah file. |
| Tambah foto | Dashboard Ian → Memories → Tambah (upload atau URL) |
| Tambah lagu | Dashboard Ian → Music → Tambah, isi judul, artis, URL mp3 |
| Edit surat utama | Dashboard Ian → Letters → tambah surat, centang **Publish** |
| Tulis time capsule | Dashboard Ian → Time Capsule |

**Penting untuk time capsule:** tulis isinya hanya lewat dashboard. Jangan menaruh teks capsule di `index.html`, karena siapa pun bisa membuka *view-source* dan membacanya.

## Keamanan

- `apiKey` Firebase di `index.html` memang publik; yang melindungi data adalah **Rules** dan Authentication, jadi langkah 2 tidak boleh dilewati.
- Tidak ada password, service account, atau rahasia lain di kode.
- Pembatasan akses sepenuhnya dipaksa di Rules (lihat tabel di atas); frontend hanya mengatur tampilan.
- Foto bawaan dan lagu bawaan ada di dalam `index.html`, jadi siapa pun yang tahu alamat situs bisa mengunduh file itu. Situs ini hanya melindungi **data di database**, bukan isi HTML. Jangan menaruh materi yang benar-benar rahasia di HTML.
- Disarankan: ganti password kedua akun jika pernah dibagikan lewat chat, dan batasi penggunaan API key di Google Cloud Console (HTTP referrer = domain GitHub Pages).

## Batasan yang jujur

- Ditulis dan diuji dengan **Firebase tiruan** (login, semua halaman Aza dan Ian, kirim surat, galeri, playlist). **Belum diuji langsung ke project Firebase asli**; uji dengan daftar di bawah.
- Foto yang diunggah dari dashboard disimpan sebagai teks di Realtime Database (batas gratis 1 GB, dan semuanya dimuat bersamaan), jadi cocok untuk puluhan foto, bukan ratusan.
- Audio tambahan hanya lewat URL; Firebase Storage tidak dipakai karena memerlukan paket berbayar.
- Nama lagu bawaan ditulis manual; ubah di `EMBED_SONGS` di `index.html` jika perlu.
- Belum ada pembatasan jumlah surat dari Aza (anti-spam), verifikasi email, atau backup otomatis.

## Daftar uji setelah deploy

1. Login Ian → masuk dashboard. Login Aza → masuk tampilan Aza.
2. Password salah → muncul pesan "belum cocok".
3. Ian publish surat → muncul di menu Surat milik Aza. Unpublish → kembali ke surat bawaan.
4. Aza kirim surat → konfirmasi terkirim; di dashboard Ian muncul notifikasi dan badge belum dibaca.
5. Login Aza, buka console browser lalu coba baca `inbox` → harus **Permission denied**.
6. Time capsule: sebelum waktu buka hanya amplop dan countdown; ubah jam HP Aza → isi tetap tidak terbuka.
7. Buka di HP Android: tidak ada scroll horizontal; musik hanya bunyi setelah tombol play ditekan.

## Troubleshooting

| Gejala | Kemungkinan penyebab |
|---|---|
| "Permission denied" di mana-mana | Rules belum di-publish, atau UID di Rules berbeda dengan UID akun |
| "Akun ini tidak punya akses" | UID di `index.html` (`IAN_UID` / `AZA_UID`) tidak cocok dengan akun yang login |
| Login gagal terus | Email/Password belum diaktifkan, atau domain belum masuk Authorized domains |
| Tampilan polos / error | File `index.html` tidak lengkap terupload; unggah ulang dan buka di Incognito |
| Lagu tidak bunyi | Browser menahan pemutaran; tekan tombol play sekali lagi |
| Countdown time capsule aneh | Periksa waktu buka di dashboard Ian → Time Capsule |

---

*A whole little December, made by Ian. For Aza. ♡*
