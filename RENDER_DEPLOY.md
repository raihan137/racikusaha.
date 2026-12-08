# RacikUsaha — Deploy Laravel 11 ke Render

Project ini disiapkan untuk Docker Web Service di Render dengan MySQL sebagai database terpisah.

## Yang sudah disiapkan
- Dockerfile multi-stage: PHP 8.3 + Apache, Composer production dependencies, dan Vite assets.
- Ekstensi PHP `pdo_mysql` dan ekstensi umum Laravel.
- Entrypoint memakai port dari Render dan menjalankan `php artisan migrate --force`.
- `.dockerignore` agar `.env`, `vendor`, `node_modules`, dan file lokal tidak ikut image.

## 1. Push project ke GitHub
1. Ekstrak ZIP ini.
2. Buat repository GitHub baru.
3. Pastikan file `.env` TIDAK di-upload. `.gitignore` sudah mengecualikannya.
4. Upload seluruh isi folder project ke root repository.

## 2. Buat MySQL di Render
Ikuti panduan resmi Render: https://render.com/docs/deploy-mysql
- Buat Private Service dari template/repository `render-examples/mysql`.
- Gunakan MySQL 8.
- Set `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, dan `MYSQL_ROOT_PASSWORD`.
- Tambahkan Persistent Disk dengan mount path `/var/lib/mysql`.
- Catat hostname internal service (format umumnya `nama-service:3306`), nama database, username, dan password.
- Pastikan MySQL dan Laravel berada di workspace dan region Render yang sama.

## 3. Buat Laravel Web Service
1. Render Dashboard → New → Web Service → pilih repository GitHub.
2. Runtime/Language: **Docker** (Render akan membaca `Dockerfile`).
3. Deploy service, lalu buka Environment dan tambahkan:

| Key | Value |
|---|---|
| `APP_NAME` | `RacikUsaha` |
| `APP_ENV` | `production` |
| `APP_DEBUG` | `false` |
| `APP_KEY` | hasil `php artisan key:generate --show` dari lokal |
| `APP_URL` | URL `https://...onrender.com` setelah service dibuat |
| `DB_CONNECTION` | `mysql` |
| `DB_HOST` | hostname internal MySQL, tanpa `:3306` |
| `DB_PORT` | `3306` |
| `DB_DATABASE` | nilai `MYSQL_DATABASE` |
| `DB_USERNAME` | nilai `MYSQL_USER` |
| `DB_PASSWORD` | nilai `MYSQL_PASSWORD` |
| `SESSION_DRIVER` | `file` |
| `CACHE_STORE` | `file` |
| `QUEUE_CONNECTION` | `sync` |
| `FILESYSTEM_DISK` | `local` |
| `RUN_MIGRATIONS` | `true` |

Jangan memasukkan `APP_KEY` atau password ke GitHub. Isi semuanya melalui Environment di Render. Untuk membuat APP_KEY lokal: `php artisan key:generate --show` (jangan bagikan hasilnya di chat).

## 4. Jalankan deploy dan cek
- Tunggu deploy selesai dan buka URL service.
- Jika deploy gagal, buka **Logs** di Render dan kirim bagian error (hapus password, token, dan nilai APP_KEY).
- Migrasi database dijalankan saat container mulai. Pastikan MySQL sudah berstatus Live terlebih dahulu.

## Catatan penting untuk project ini
- Ada file `database/sql/triggers.sql`. Trigger tersebut **tidak dibuat otomatis** oleh Laravel migration. Setelah migrasi berhasil, jalankan isi SQL tersebut pada MySQL satu kali menggunakan koneksi SQL yang terhubung ke database Render. Jangan jalankan ulang jika trigger dengan nama yang sama sudah ada.
- Seeder berisi akun demo dengan password bawaan yang lemah. Jangan jalankan `php artisan db:seed` pada deployment publik sebelum mengganti password/akun demo.
- `SESSION_DRIVER=file`, cache file, dan queue sync dipilih agar aplikasi tidak mengandalkan tabel `sessions`/`cache`/`jobs` saat boot. Aplikasi menyimpan foto resep ke disk `public`; symlink `public/storage` dibuat saat container mulai. File lokal Render bersifat sementara. Agar foto tidak hilang saat deploy/restart, tambahkan Persistent Disk pada Web Service dengan mount path `/var/www/html/storage/app/public` (fitur disk memerlukan paket berbayar), atau pindahkan upload ke object storage.
- Render tidak menyediakan MySQL managed seperti Render Postgres; MySQL berjalan sebagai private service yang perlu dikelola sendiri, dengan persistent disk dan backup database terpisah.

## Referensi resmi
- Deploy MySQL: https://render.com/docs/deploy-mysql
- Docker di Render: https://render.com/docs/docker
- Deploy Laravel: https://render.com/docs/deploy-php-laravel-docker
