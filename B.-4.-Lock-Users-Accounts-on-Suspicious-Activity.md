### Langkah-langkah untuk Menonaktifkan Akun Pengguna Berdasarkan Aktivitas Mencurigakan

#### 1. **Buat Akun Pengguna dengan Pengaturan Lock**  
Gunakan skrip di atas untuk membuat akun pengguna baru dengan penguncian berdasarkan percobaan login gagal.
```sql
CREATE USER 'demo_user'@'localhost' IDENTIFIED BY 'userpassword'
FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 2;
```

#### 2. **Periksa Pengaturan Akun Pengguna**  
Untuk memeriksa apakah penguncian berhasil diterapkan pada akun, gunakan perintah berikut untuk melihat status akun pengguna:

```sql
SHOW CREATE USER 'demo_user'@'localhost';
```

#### 3. **Menonaktifkan Penguncian Akun**  
Jika ingin menonaktifkan penguncian pada akun pengguna, cukup gunakan perintah `ALTER USER` untuk menghapus pengaturan penguncian:

```sql
ALTER USER 'demo_user'@'localhost' FAILED_LOGIN_ATTEMPTS 2 PASSWORD_LOCK_TIME 5;
```

### Catatan Tambahan
- Pengaturan ini sangat berguna untuk meningkatkan keamanan server MySQL dengan membatasi akses tidak sah ke akun pengguna.
- Jika terlalu banyak akun yang terkunci karena pengaturan ini, pastikan untuk memantau dan memulihkan akun yang terkunci secara manual dengan menyetel waktu penguncian yang lebih rendah.