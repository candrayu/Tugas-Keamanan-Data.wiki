# Panduan Pengelolaan Akun dan Privilege di MySQL

Berikut adalah langkah-langkah untuk mengelola akun pengguna, memberikan privilege, dan keamanan dalam basis data MySQL.

## 1. **Create Account dan Grant Privileges**

- **Create Account** adalah proses membuat akun baru untuk pengguna di dalam sistem basis data.
- **Grant Privileges** adalah memberikan hak akses tertentu kepada pengguna untuk melakukan operasi pada basis data, seperti mengakses tabel, menjalankan query, atau mengubah data.

Contoh perintah SQL untuk membuat akun `candraayu` dan memberikan akses tertentu:

```sql
CREATE USER 'candraayu'@'localhost' IDENTIFIED BY 'Candrayu28';
GRANT SELECT, INSERT, UPDATE ON *.* TO 'candraayu'@'localhost';
```

Untuk akun andra:

```sql
CREATE USER 'andra'@'localhost' IDENTIFIED BY 'andra123';
```

```sql
SHOW CREATE USER 'andra'@'localhost';
```

```sql
GRANT ALL PRIVILEGES ON *.* TO *.* TO 'andra'@'localhost';
```

```sql
SHOW GRANTS FOR 'andra'@'localhost';
```