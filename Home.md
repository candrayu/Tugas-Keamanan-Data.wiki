# Instalasi MySQL 8.0

## 1. Unduh MySQL Installer

- Kunjungi situs resmi MySQL di [https://dev.mysql.com/downloads/installer/](https://dev.mysql.com/downloads/installer/).
- Pilih versi MySQL Installer yang sesuai dengan sistem operasi Anda (Windows).
- Klik tombol "Download" dan pilih opsi untuk mengunduh file installer.

## 2. Jalankan Installer

- Setelah unduhan selesai, buka file installer yang telah diunduh.
- Pilih jenis instalasi yang diinginkan:
  - Developer Default
  - Server Only
  - Custom
- Klik "Next" untuk melanjutkan.

## 3. Pilih Komponen

- Jika Anda memilih instalasi kustom, pilih komponen yang ingin diinstal, seperti MySQL Server, MySQL Workbench, dan lainnya. Klik "Next".

### Konfigurasi MySQL Server

- Ikuti petunjuk untuk mengonfigurasi server MySQL, termasuk pengaturan port, autentikasi, dan pembuatan akun root.
- Anda akan diminta untuk mengatur password untuk akun root. Pastikan untuk mencatat password ini.

## 4. Selesaikan Instalasi

- Setelah konfigurasi selesai, klik "Execute" untuk memulai proses instalasi.
- Tunggu hingga instalasi selesai, kemudian klik "Finish".

# Pembuktian bahwa MySQL Sudah Terinstal

## 1. Buka Command Prompt

- Tekan `Win + R`, ketik `cmd`, dan tekan Enter untuk membuka Command Prompt.

## 2. Cek Versi MySQL

- Ketik perintah berikut untuk memeriksa apakah MySQL terinstal dan untuk melihat versinya:

```bash
mysql --version
```
### Hasil Capture

Berikut adalah hasil capture yang saya ambil:

![Screenshot](mysql__version.jpg)

- Jika MySQL terinstal dengan benar, Anda akan melihat output yang menunjukkan versi MySQL yang terinstal, seperti:
  ```
  mysql Ver 8.0.XX for Win64 on x86_64 (MySQL Community Server - GPL)
  ```
## 3. Masuk ke MySQL

- Coba masuk ke MySQL dengan perintah berikut:

```bash
mysql -u root -p
```

- Masukkan password yang telah Anda atur selama instalasi. Jika berhasil, Anda akan melihat prompt MySQL, yang menandakan bahwa instalasi berhasil.

## 4. Tampilkan Database

- Setelah masuk ke MySQL, ketik perintah berikut untuk menampilkan daftar database:

```sql
SHOW DATABASES;
```

- Jika Anda melihat daftar database, ini menunjukkan bahwa MySQL berfungsi dengan baik.
