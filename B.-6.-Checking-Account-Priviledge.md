# Checking Account Privileges di MySQL

Untuk memeriksa hak akses (privileges) yang diberikan pada akun pengguna di MySQL, terdapat dua perintah utama yang bisa digunakan:
1. **SHOW GRANTS**: Untuk melihat hak akses atau privileges yang dimiliki oleh akun pengguna.
2. **SHOW CREATE USER**: Untuk melihat informasi tentang akun pengguna, seperti pengaturan login dan properti non-privilege lainnya.

### 1. **Melihat Privileges dengan `SHOW GRANTS`**

Perintah `SHOW GRANTS` digunakan untuk melihat hak akses yang diberikan kepada akun pengguna tertentu. Berikut adalah cara menggunakannya untuk memeriksa hak akses untuk akun yang telah dibuat, yaitu `candraayu` dan `andra`.

#### Contoh untuk `candraayu`:

```sql
SHOW GRANTS FOR 'candraayu'@'localhost';
```

Perintah ini akan menampilkan semua hak akses yang dimiliki oleh pengguna `candraayu` pada host `localhost`. Misalnya, jika pengguna tersebut memiliki akses penuh ke semua database, hasilnya bisa berupa:

```sql
GRANT ALL PRIVILEGES ON *.* TO 'candraayu'@'localhost' WITH GRANT OPTION;
```

#### Contoh untuk `andra`:

```sql
SHOW GRANTS FOR 'andra'@'localhost';
```

Perintah ini akan menampilkan hak akses yang diberikan kepada pengguna `andra`. Misalnya, jika pengguna tersebut hanya memiliki hak akses untuk `SELECT`, `INSERT`, dan `UPDATE`, hasilnya bisa berupa:

```sql
GRANT SELECT, INSERT, UPDATE ON *.* TO 'andra'@'localhost';
```

### 2. **Melihat Properti Non-Privilege dengan `SHOW CREATE USER`**

Selain memeriksa hak akses, Anda juga bisa melihat properti non-privilege untuk akun pengguna menggunakan perintah `SHOW CREATE USER`. Perintah ini akan menampilkan informasi lebih lengkap tentang akun pengguna, termasuk pengaturan seperti password, akun penguncian, dan pengaturan lainnya.

#### Contoh untuk `candraayu`:

```sql
SHOW CREATE USER 'candraayu'@'localhost';
```

Perintah ini akan menampilkan informasi akun pengguna `candraayu`, termasuk informasi seperti password, serta status penguncian (jika ada). Hasil yang mungkin muncul adalah:

```sql
CREATE USER 'candraayu'@'localhost' IDENTIFIED BY 'Candrayu28';
```

#### Contoh untuk `andra`:

```sql
SHOW CREATE USER 'andra'@'localhost';
```

Perintah ini akan menampilkan informasi akun pengguna `andra`, misalnya seperti ini:

```sql
CREATE USER 'andra'@'localhost' IDENTIFIED BY 'andra123';
```

### Ringkasan

- **SHOW GRANTS**: Digunakan untuk memeriksa hak akses yang dimiliki oleh pengguna, seperti akses database, tabel, atau perintah tertentu.
- **SHOW CREATE USER**: Digunakan untuk melihat informasi non-privilege tentang akun pengguna, seperti pengaturan login dan status penguncian akun.

Dengan menggunakan perintah-perintah ini, Anda dapat mengelola hak akses dan properti akun pengguna di MySQL dengan lebih efektif.
```