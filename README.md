# BlogSaya 📝

Blog pribadi berbasis **Laravel** dengan fitur artikel, komentar, kategori, dan panel admin. Dibangun menggunakan Bootstrap 5, Font Awesome, serta desain modern bertema teal.

![Laravel](https://img.shields.io/badge/Laravel-12.x-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)

---

## ✨ Fitur

### Publik
- **Home** — Hero section, statistik, dan artikel terbaru.
- **Blog** — Daftar artikel dengan pagination dan filter kategori.
- **Detail Artikel** — Menampilkan konten, view counter, dan fitur berbagi ke media sosial.
- **Komentar** — Form komentar dengan nama, email, isi komentar, dan validasi.
- **About** — Profil penulis, skills, dan media sosial.

### Admin (`/admin/artikel`)
- **Dashboard Artikel** — Tabel seluruh artikel, termasuk draft dan publish.
- **Tambah Artikel** — Form artikel dengan upload gambar, kategori, dan status.
- **Edit Artikel** — Memperbarui konten, mengganti gambar, dan mengubah status.
- **Hapus Artikel** — Menghapus artikel dengan konfirmasi sekaligus menghapus gambar dari storage.
- **Hapus Komentar** — Menghapus komentar melalui `CommentController::destroy()`.

### Teknis
- **Slug Otomatis** — Dibuat dari judul menggunakan `Str::slug()` dan model event.
- **View Counter** — Bertambah setiap kali artikel dibuka.
- **Status Artikel** — Mendukung status `draft` dan `publish`.
- **Filter Kategori** — Menggunakan query string `?kategori=...`.
- **Pagination** — 6 artikel per halaman pada blog dan 10 artikel per halaman pada admin.
- **Upload Gambar** — Menyimpan gambar ke `storage/app/public/artikel/`.
- **Accessor Gambar** — Menggunakan `$artikel->gambar_url` dengan fallback gambar default.

---

## 🛠️ Teknologi

| Lapisan | Teknologi |
|---|---|
| Backend | Laravel 12 (PHP 8.2+) |
| Database | MySQL / MariaDB (default), SQLite (opsional) |
| Frontend | Blade Templates, Bootstrap 5.3, Font Awesome 6.4 |
| Font | Inter (Google Fonts) |
| Storage | Laravel Filesystem (`public` disk) |
| Testing | PHPUnit (default Laravel) |

---

## 📁 Struktur Proyek

```text
blog/
├── app/
│   ├── Http/Controllers/
│   │   ├── ArtikelController.php      # CRUD artikel (publik + admin)
│   │   ├── CommentController.php      # Store & destroy komentar
│   │   └── Controller.php
│   ├── Models/
│   │   ├── Artikel.php                # Model artikel + relasi comments
│   │   ├── Comment.php                # Model komentar + relasi artikel
│   │   └── User.php                   # Model user (default Laravel)
│   └── Providers/
│       └── AppServiceProvider.php
├── config/                            # Konfigurasi Laravel
├── database/
│   ├── migrations/
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 0001_01_01_000001_create_cache_table.php
│   │   ├── 0001_01_01_000002_create_jobs_table.php
│   │   ├── 2026_05_01_152621_create_artikels_table.php
│   │   └── 2026_05_01_172358_create_comments_table.php
│   └── seeders/
│       └── DatabaseSeeder.php
├── resources/
│   └── views/
│       ├── layouts/
│       │   └── app.blade.php          # Layout utama (navbar, footer, CSS)
│       ├── home.blade.php             # Halaman home
│       ├── about.blade.php            # Halaman about
│       ├── blog/
│       │   ├── index.blade.php        # Daftar artikel + filter + pagination
│       │   └── show.blade.php         # Detail artikel + komentar
│       └── admin/
│           └── artikel/
│               ├── index.blade.php    # Dashboard admin
│               ├── create.blade.php   # Form tambah artikel
│               └── edit.blade.php     # Form edit artikel
├── routes/
│   ├── console.php
│   └── web.php                        # Route definition
├── .env.example
├── .gitignore
├── artisan
├── composer.json
├── composer.lock
├── package.json
├── phpunit.xml
├── README.md
└── vite.config.js
```

---

## 🚀 Cara Menjalankan

### 1. Prasyarat

Pastikan perangkat sudah memiliki:

- **PHP** ≥ 8.2
- **Composer**
- **MySQL/MariaDB** atau SQLite
- **Node.js** ≥ 18 dan npm (opsional, untuk Vite)

### 2. Clone Repository

```bash
git clone https://github.com/<username>/blog.git
cd blog
```

### 3. Install Dependensi

```bash
composer install
npm install
```

### 4. Konfigurasi Environment

```bash
cp .env.example .env
php artisan key:generate
```

### 5. Konfigurasi Database

Edit file `.env` sesuai konfigurasi database yang digunakan.

Contoh konfigurasi MySQL:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_blog
DB_USERNAME=root
DB_PASSWORD=
```

Buat database MySQL:

```bash
mysql -u root -p -e "CREATE DATABASE db_blog CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

> **Catatan:** Jika menggunakan SQLite, atur `DB_CONNECTION=sqlite` dan buat file `database/database.sqlite`.

### 6. Migrasi Database

```bash
php artisan migrate
```

> **Penting:** Pastikan migration untuk tabel `sessions` tersedia. Jika muncul error `Table 'db_blog.sessions' doesn't exist`, jalankan migrasi atau ubah konfigurasi `SESSION_DRIVER=file` pada file `.env`.

### 7. Link Storage

Untuk mengaktifkan akses file gambar yang diunggah:

```bash
php artisan storage:link
```

Perintah ini membuat symbolic link:

```text
public/storage → storage/app/public
```

### 8. Jalankan Aplikasi

```bash
php artisan serve
```

Buka aplikasi melalui browser:

```text
http://localhost:8000
```

### 9. Build Asset (Opsional)

Untuk menjalankan Vite dalam mode development:

```bash
npm run dev
```

Untuk build asset production:

```bash
npm run build
```

> **Catatan:** Project ini menggunakan CSS inline dan Bootstrap CDN, sehingga Vite tidak wajib dijalankan untuk penggunaan fitur yang tersedia.

---

## 🗄️ Skema Database

### Tabel `artikels`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `bigint` (PK) | ID artikel |
| `judul` | `varchar(200)` | Judul artikel |
| `slug` | `varchar(200)` UNIQUE | Slug dari judul |
| `isi` | `text` | Konten artikel |
| `gambar` | `varchar(255)` NULL | Path gambar di storage |
| `kategori` | `varchar(50)` | Default `Umum` |
| `status` | `enum('draft','publish')` | Default `draft` |
| `views` | `int` | Default `0` |
| `created_at`, `updated_at` | `timestamp` | Waktu pembuatan dan pembaruan |

### Tabel `comments`

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `bigint` (PK) | ID komentar |
| `artikel_id` | `bigint` (FK) | Relasi ke `artikels.id` (CASCADE) |
| `nama` | `varchar(100)` | Nama komentator |
| `email` | `varchar(100)` | Email komentator |
| `isi` | `text` | Isi komentar |
| `created_at`, `updated_at` | `timestamp` | Waktu pembuatan dan pembaruan |

### Relasi Database

- `artikels` **hasMany** `comments` — Satu artikel dapat memiliki banyak komentar.
- `comments` **belongsTo** `artikels` — Setiap komentar dimiliki oleh satu artikel.
- Penghapusan artikel akan menghapus komentar terkait melalui CASCADE.

---

## 🧪 Uji Coba Fitur

Gunakan checklist berikut untuk memastikan fitur aplikasi berjalan dengan baik.

- [ ] Buka `/` — halaman home tampil dengan artikel terbaru.
- [ ] Buka `/blog` — daftar artikel, filter kategori, dan pagination berfungsi.
- [ ] Klik artikel — detail artikel tampil dan view counter bertambah.
- [ ] Isi form komentar — komentar berhasil ditampilkan di bawah artikel.
- [ ] Submit komentar kosong — validasi error muncul.
- [ ] Buka `/admin/artikel` — dashboard admin tampil.
- [ ] Tambah artikel — artikel baru muncul di `/blog` jika status `publish`.
- [ ] Edit artikel — perubahan berhasil disimpan.
- [ ] Hapus artikel — artikel terhapus dan gambar ikut dihapus dari storage.
- [ ] Buka `/about` — profil penulis tampil.

---

## 🔐 Keamanan & Catatan

### Yang Sudah Baik

- **Validasi Server-side** — Menggunakan `$request->validate()` pada `ArtikelController` dan `CommentController`.
- **CSRF Protection** — Menggunakan `@csrf` pada form serta `@method('PUT')` dan `@method('DELETE')` untuk method spoofing.
- **Mass Assignment Protection** — Menggunakan `$fillable` pada model `Artikel` dan `Comment`.
- **Blade Escaping** — Menggunakan `{{ }}` untuk output. Ekspresi `{!! nl2br(e(...)) !!}` juga melakukan escaping sebelum menampilkan konten.
- **Foreign Key Constraint** — Relasi `comments.artikel_id` ke `artikels.id` menggunakan CASCADE.
- **Slug Unique** — Mencegah duplikasi slug artikel.
- **File Upload Validation** — Memvalidasi gambar menggunakan `image|mimes:jpeg,png,jpg|max:10240`.
- **Environment Protection** — File `.env` dimasukkan ke `.gitignore`.

### Catatan yang Perlu Diperhatikan

- ⚠️ **Belum Ada Autentikasi Admin** — Siapa pun dapat mengakses `/admin/artikel` dan melakukan CRUD artikel. Autentikasi seperti Laravel Breeze atau Jetstream perlu ditambahkan sebelum aplikasi dipublikasikan.
- ⚠️ **Penghapusan Komentar Belum Memeriksa Autentikasi** — `CommentController::destroy()` belum memiliki pemeriksaan autentikasi, sehingga perlu dilindungi agar tidak dapat diakses sembarang pengguna.
- ⚠️ **Variabel `$defaultPhoto`** — Pada `about.blade.php`, variabel ini belum didefinisikan. Jika gambar profil tidak tersedia, dapat terjadi error `Undefined variable $defaultPhoto`.
- ⚠️ **Validasi Artikel pada Komentar** — `CommentController::store()` perlu memastikan `$artikelId` merujuk pada artikel yang benar-benar tersedia.
- ⚠️ **Penghapusan File Gambar** — `ArtikelController::update()` menggunakan `unlink()` tanpa pemeriksaan permission file. Perlu penanganan error agar proses tidak gagal ketika permission bermasalah.
- ⚠️ **Slug Kosong** — `Str::slug($request->judul)` berpotensi menghasilkan slug kosong jika judul hanya berisi simbol. Sebaiknya sediakan nilai fallback.
- ⚠️ **Belum Ada Rate Limiting** — Form komentar belum memiliki pembatasan pengiriman, sehingga berpotensi disalahgunakan untuk spam.
- ⚠️ **SQLite Database** — Pastikan `database/database.sqlite` tidak ikut masuk ke repository. Periksa konfigurasi `.gitignore`.

---

## 📝 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran. Bebas digunakan dan dimodifikasi.

---

## 👤 Author

**Information Technology Student**

BlogSaya © 2025