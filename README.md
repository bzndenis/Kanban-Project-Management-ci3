# Kanban Project Management CI3

Aplikasi manajemen proyek dan tim bergaya Kanban berbasis CodeIgniter 3 dan MySQL/MariaDB dengan autentikasi pengguna.

## Fitur Utama

- Autentikasi pengguna: registrasi & login (`/index.php/auth/login`, `/index.php/auth/register_process`, `/index.php/auth/login_process`)
- Beranda & manajemen proyek/tim (`/index.php/home`, `/index.php/kanban`)

## Struktur Utama

- `application/controllers/` — `Auth.php`, `Home.php`, `Kanban.php`, `Welcome.php`
- `kanban_app.sql` — Skema database `kanban_app`

## Cara Menjalankan

1. Buat database MySQL/MariaDB bernama `kanban_app` dan impor `kanban_app.sql`.
2. Sesuaikan koneksi database di `application/config/database.php` (atau `application/config/development/database.php` untuk lingkungan `development`).
3. Jalankan PHP built-in server dari root repositori:

```bash
php -S 0.0.0.0:3000
```

Akses halaman login di `http://localhost:3000/index.php/auth/login`.
