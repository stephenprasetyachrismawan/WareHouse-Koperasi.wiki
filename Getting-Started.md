# Getting Started

Panduan lengkap menjalankan WareHouse Koperasi secara lokal, mulai dari fork/clone, sampai aplikasi bisa dibuka di browser. Ada dua jalur — pilih salah satu, tidak perlu keduanya:

- **[Opsi A — Tanpa Docker (native)](#opsi-a--tanpa-docker-native)**: PHP, Composer, Node, dan database di-install langsung di mesin Anda. Cocok kalau Anda sudah biasa develop PHP secara native, atau tidak ingin memakai Docker sama sekali.
- **[Opsi B — Dengan Docker](#opsi-b--dengan-docker)**: semua dependency (PHP, database) berjalan dalam container, mesin Anda hanya perlu Docker. Topologinya sama persis dengan yang jalan di VPS development (lihat [Server Provisioning](Server-Provisioning)) — jadi bug yang muncul lebih mirip dengan kondisi nyata.

Untuk paham *kenapa* proyek ini disusun seperti ini (bukan cuma *bagaimana* menjalankannya), lanjut ke [Architecture](Architecture) setelah aplikasi berhasil jalan.

## 0. Fork atau clone

Kalau Anda kontributor eksternal (bukan salah satu dari 3 anggota kelompok di README), **fork dulu** repo ini ke akun GitHub Anda, lalu clone fork Anda:

```bash
git clone https://github.com/<username-anda>/WareHouse-Koperasi.git
cd WareHouse-Koperasi
```

Kalau Anda punya akses langsung ke repo (kolaborator), clone langsung:

```bash
git clone https://github.com/stephenprasetyachrismawan/WareHouse-Koperasi.git
cd WareHouse-Koperasi
```

---

## Opsi A — Tanpa Docker (native)

### A.1 Prasyarat

Install di mesin Anda:

- **PHP 8.3–8.5** (proyek pakai fitur PHP 8.4) beserta ekstensi umum Laravel (`pdo_pgsql` atau `pdo_sqlite`, `mbstring`, `xml`, `curl`, `zip`, `gd`/`imagick` untuk evidence foto)
- **Composer 2**
- **Node.js versi LTS aktif** + npm
- **PostgreSQL** (opsional untuk dev cepat — SQLite juga bisa, lihat langkah 4) dan **Redis** (opsional untuk dev cepat — cache/queue/session bisa database-backed)

Cek versi:

```bash
php -v
composer -V
node -v
npm -v
```

### A.2 Install dependency

```bash
composer install
npm install
```

### A.3 Konfigurasi environment

```bash
cp .env.example .env
php artisan key:generate
```

Buka `.env`, minimal isi:

```dotenv
APP_URL=http://localhost:8000

# Cara tercepat untuk dev lokal tanpa install PostgreSQL/Redis: pakai SQLite
# + cache/queue/session database-backed (persis topologi yang jalan di VPS
# development — lihat Deployment).
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/ke/proyek/database/database.sqlite
CACHE_STORE=database
QUEUE_CONNECTION=database
SESSION_DRIVER=database

# Kalau mau lebih dekat dengan arsitektur target production (lihat
# Architecture), pakai PostgreSQL + Redis lokal alih-alih baris di atas:
# DB_CONNECTION=pgsql
# DB_HOST=127.0.0.1
# DB_PORT=5432
# DB_DATABASE=warehouse_koperasi
# DB_USERNAME=postgres
# DB_PASSWORD=
# CACHE_STORE=redis
# QUEUE_CONNECTION=redis
# SESSION_DRIVER=redis

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=${APP_URL}/auth/google/callback
```

Kalau pakai SQLite, buat dulu file databasenya:

```bash
touch database/database.sqlite
```

`GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` opsional untuk dev murni lokal (login Google tidak akan berfungsi tanpanya, tapi Anda tetap bisa login lewat user hasil seeder — lihat langkah A.5).

### A.4 Laravel Boost — wajib

```bash
composer require laravel/boost --dev
php artisan boost:install
```

### A.5 Migrate & seed

```bash
php artisan migrate
php artisan db:seed
```

Lihat `PRD.md` bagian "Dummy Data Generator" untuk tahu akun demo apa saja yang dibuat seeder (role, email, dsb).

### A.6 Jalankan

```bash
npm run build
composer run dev
```

`composer run dev` menjalankan server Laravel, queue worker, Reverb (realtime), dan Vite dev server sekaligus. Buka **http://localhost:8000**.

---

## Opsi B — Dengan Docker

Jalur ini pakai `deploy/compose.yaml` yang sama persis dengan yang jalan di VPS (5 service: `web`, `app`, `queue`, `scheduler`, `reverb`) — bedanya, di sini image-nya **dibuild lokal**, bukan ditarik dari GHCR.

### B.1 Prasyarat

- **Docker** + **Docker Compose v2** (`docker compose version` harus jalan)

### B.2 Siapkan environment

```bash
cp .env.docker.example .env
```

Buka `.env`, isi minimal:

```dotenv
APP_KEY=          # isi setelah container pertama kali jalan, lihat B.4
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
```

Nilai lain di `.env.docker.example` (SQLite path, `CACHE_STORE=database`, dst.) sudah sesuai untuk dev lokal — tidak perlu diubah.

### B.3 Build image lokal

`deploy/compose.yaml` sendiri tidak punya `build:` context (di VPS, image selalu ditarik jadi, tidak pernah dibuild di host — lihat [Deployment](Deployment)). Untuk lokal, build dulu kedua target langsung dari `Dockerfile` di root repo, beri nama tag bebas:

```bash
docker build --target runtime -t warehouse-koperasi-app \
  --build-arg VITE_REVERB_APP_KEY=local-dev \
  --build-arg VITE_REVERB_HOST=localhost \
  --build-arg VITE_REVERB_PORT=8080 \
  --build-arg VITE_REVERB_SCHEME=http .

docker build --target web -t warehouse-koperasi-web \
  --build-arg VITE_REVERB_APP_KEY=local-dev \
  --build-arg VITE_REVERB_HOST=localhost \
  --build-arg VITE_REVERB_PORT=8080 \
  --build-arg VITE_REVERB_SCHEME=http .
```

### B.4 Generate APP_KEY, lalu jalankan

```bash
APP_IMAGE=warehouse-koperasi-app WEB_IMAGE=warehouse-koperasi-web \
  docker compose --project-directory deploy run --rm app php artisan key:generate --show
```

Salin hasilnya ke `APP_KEY=` di `.env`, lalu:

```bash
APP_IMAGE=warehouse-koperasi-app WEB_IMAGE=warehouse-koperasi-web \
  docker compose --project-directory deploy up -d
```

### B.5 Migrate & seed

```bash
APP_IMAGE=warehouse-koperasi-app WEB_IMAGE=warehouse-koperasi-web \
  docker compose --project-directory deploy exec app php artisan migrate --seed
```

Buka **http://localhost:8000**.

:::note
`deploy/compose.yaml` mem-publish port `8000` (web) dan `8080` (Reverb) hanya ke `127.0.0.1` — sesuai desainnya untuk di belakang reverse proxy di VPS. Untuk akses dari mesin lain di jaringan lokal Anda, ubah binding port di compose file (jangan commit perubahan itu).
:::

### Jangan bingung dengan `deploy-development.sh`

`deploy/deploy-development.sh` dan `deploy/rollback-development.sh` **bukan** untuk dev lokal — itu skrip yang jalan di VPS lewat GitHub Actions, menarik image immutable dari GHCR (lihat [Deployment](Deployment)). Untuk lokal, cukup langkah B.1–B.5 di atas.

---

## Setelah aplikasi jalan

- Jalankan test: lihat [Testing and Quality](Testing-and-Quality).
- Paham struktur kodenya: lihat [Architecture](Architecture) dan [Domain Modules Reference](Domain-Modules-Reference).
- Mau kontribusi (branch/PR/commit): lihat [Contributing](Contributing).
- Kerja bareng AI coding agent (Claude Code, dst.) di repo ini: lihat [Agent Prompt](Agent-Prompt).
