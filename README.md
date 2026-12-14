cat > README.md <<'EOF'
# StudyMate

Aplikasi web untuk mengelola mata kuliah dan tugas kuliah.

- **Admin**: mengelola mata kuliah, melihat daftar mahasiswa dan semua tugas.
- **Mahasiswa**: melihat mata kuliah, menambah dan mengelola tugas, mengubah status tugas.

**Teknologi:** Laravel 13, PHP 8.3, PostgreSQL 16, Tailwind CSS + Vite, Docker.

Project UAP Praktikum Cloud Computing, Universitas Lampung.

## Prasyarat

- Docker Desktop (sudah termasuk Docker Compose)
- Port `8000` pada komputer tidak sedang dipakai

## Cara Menjalankan

1. Clone repository:

   ```bash
   git clone https://github.com/RizkaAprilia1504/studyMate-cc.git
   cd studyMate-cc
   ```

2. Build image dan jalankan container:

   ```bash
   docker compose up -d --build
   ```

   Build pertama membutuhkan beberapa menit. Migrasi database berjalan otomatis saat container `app` menyala.

3. Isi data contoh (cukup sekali):

   ```bash
   docker compose exec app php artisan db:seed
   ```

4. Buka aplikasi di browser: http://localhost:8000

## Akun Demo

| Peran | Email | Password |
|---|---|---|
| Admin | `admin@studymate.test` | `password` |
| Mahasiswa | `mahasiswa@studymate.test` | `password` |

## Perintah Berguna

| Perintah | Fungsi |
|---|---|
| `docker compose ps` | Melihat status container |
| `docker compose logs -f app` | Melihat log aplikasi |
| `docker compose down` | Menghentikan container (data database tetap ada) |
| `docker compose down -v` | Menghentikan container dan menghapus data database |

## Struktur Docker

| File | Fungsi |
|---|---|
| `Dockerfile` | Membangun image aplikasi (build aset Vite, lalu PHP 8.3 + ekstensi `pdo_pgsql` + Composer) |
| `compose.yaml` | Menjalankan service `app` (Laravel) dan `db` (PostgreSQL) dengan volume `pgdata` |
| `.env.docker` | Konfigurasi aplikasi di dalam Docker (`DB_HOST=db` adalah nama service database) |
| `.dockerignore` | Daftar file yang tidak dimasukkan ke image |

## Anggota Kelompok

| Nama | NPM |
|---|---|
| Khaila Noverisya N | 2417051022 |
| Rizka Aprilia | 2417051066 |
| Sakinah | 2417051024 |
| Annisa Syifa Hakim | 2417051019 |
| Kirana Aditya M | 2417051057 |
EOF