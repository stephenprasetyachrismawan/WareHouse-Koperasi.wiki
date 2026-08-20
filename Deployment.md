# Deployment

Rujukan penuh dan mengikat: `CD.md` di root repo. Halaman ini ringkasannya + kondisi VPS yang benar-benar terverifikasi berjalan sekarang. Untuk cara *menyediakan* VPS-nya dari nol, lihat [Server Provisioning](Server-Provisioning). Untuk alur CI yang mendahului deploy, lihat [CI/CD](CI-CD).

## Prinsip inti

> **GitHub yang build. VPS cuma jalankan.**

VPS development tidak pernah build artifact aplikasi. Dia menarik image immutable, digest-pinned yang sudah dibangun dan diuji GitHub, lalu menjalankannya. VPS **tidak boleh** dipakai sebagai mesin build/CI biasa.

## Yang sungguhan berjalan sekarang (diverifikasi langsung, bukan dari dokumen)

```text
DB_CONNECTION=sqlite   (bukan PostgreSQL)
CACHE_STORE=database   (bukan Redis)
QUEUE_CONNECTION=database
SESSION_DRIVER=database
BROADCAST_CONNECTION=reverb
```

5 container, semua dari image `runtime`/`web` yang sama:

| Service | Target image | Peran |
|---|---|---|
| `web` | `web` (nginx) | Entrypoint HTTP publik, `127.0.0.1:8000` |
| `app` | `runtime` (php-fpm) | Proses aplikasi |
| `queue` | `runtime` | `php artisan queue:work` |
| `scheduler` | `runtime` | `php artisan schedule:work` |
| `reverb` | `runtime` | `php artisan reverb:start`, `127.0.0.1:8080` |

Persistensi: SQLite di named volume Docker `warehouse-koperasi-sqlite` (mount ke `storage/database`, **bukan** `database/` — direktori itu sudah berisi migrasi bawaan image, ketimpa kalau volume salah mount ke situ), private file storage di `warehouse-koperasi-private-storage`.

**Jangan deskripsikan development sebagai runtime PostgreSQL/Redis** — itu target arsitektur production yang dibuktikan CI (lihat [CI/CD](CI-CD)), bukan yang sungguhan jalan di VPS ini hari ini.

## Alur deploy normal

Deployment = **promosi manual**, bukan otomatis-saat-merge:

```text
workflow_dispatch pada ci-cd.yml, run_deploy=true
  ↓
needs: image-publish (deploy selalu pakai digest dari run yang sama)
  ↓
deploy-development job (GitHub Environment: development)
  ↓ SSH pakai secrets DEPLOY_HOST/DEPLOY_USER/DEPLOY_SSH_KEY/DEPLOY_KNOWN_HOSTS
deploy-development.sh <app-image@sha256:...> <web-image@sha256:...>
  ↓
flock lock (.deploy.lock — menolak deploy konkuren)
  ↓
catat digest sebelumnya → previous-digest.env
  ↓
docker compose pull app web (hanya digest immutable, menolak ref non-digest)
  ↓
backup SQLite (container sekali-pakai, sqlite3 .backup) + cek integritas
  ↓
php artisan migrate --force (container sekali-pakai)
  ↓
docker compose up -d --remove-orphans
  ↓
/health/live (sampai 15× retry, 2 detik) → /health/ready
  ↓
semua container running (docker compose ps) → container reverb responsif
  ↓
smoke test homepage (GET / → 200)
  ↓
catat digest saat ini → current-digest.env
```

**Tidak pernah, dalam kondisi apa pun**: `php artisan migrate:fresh`/`migrate:refresh`, `docker compose down -v`, `docker volume rm` pada volume bernama di atas, `docker build` di VPS sebagai bagian deployment.

## Jaringan Reverb (realtime)

**Sisi server** (container-ke-container, internal Docker network): `app`/`queue`/`scheduler` → `reverb:8080` lewat HTTP polos (tidak pernah keluar jaringan Docker, jadi TLS tidak perlu di sini).

**Sisi browser** (internet publik): `browser → wss://wh.stevewithcode.net/app/{key} → Cloudflare Tunnel → 127.0.0.1:8080 → Reverb`.

- Cloudflare Tunnel-nya token-based (dikelola remote), urutan ingress rule penting (rule path `/app`/`/apps` harus sebelum rule catch-all hostname) — detail penuh di [Server Provisioning](Server-Provisioning).
- `REVERB_ALLOWED_ORIGINS` **wajib host-only, tanpa skema** (`wh.stevewithcode.net`, bukan `https://wh.stevewithcode.net`).
- `REVERB_APP_KEY` publik by design (dibundel ke frontend build via Docker build ARG, sebuah GitHub Actions *variable*, bukan secret). `REVERB_APP_SECRET` server-only — tidak pernah masuk build ARG atau bundle VITE.

## Rollback

Dua kelas rollback, jangan dicampur:

- **Docker-ke-Docker normal** — `deploy/rollback-development.sh`, otomatis dipanggil `deploy-development.sh` kalau ada kegagalan setelah backup, atau manual dengan alasan. Selalu melapor jujur: `DEPLOYMENT FAILED — ROLLBACK SUCCEEDED` — deployment yang gagal lalu di-rollback **tidak pernah** dilaporkan sebagai sukses, meski sistem akhirnya sehat.
- **Legacy fallback pra-Docker** — sudah **pensiun sepenuhnya** (kode `automation/warehouse-orchestrator` yang jadi satu-satunya mekanismenya sudah dihapus dari repo). Ini murni catatan historis dari cutover pertama, bukan opsi yang masih bisa dijalankan.

## Batasan rollback: migrasi database

Rollback image **tidak membatalkan migrasi skema**. Kalau image lama dijalankan lagi terhadap skema yang sudah berubah oleh migrasi yang ikut di-rollback, kombinasinya bisa gagal health check — dan script melaporkan kegagalan itu apa adanya, bukan pura-pura sehat. Karena itu migrasi backward-incompatible/destruktif butuh desain rollout/rollback sendiri, bukan mengandalkan rollback image.

## Production

**Belum ada** — tidak ada GitHub Environment production, tidak ada jalur deploy production, tidak ada migrasi PostgreSQL/Redis/S3 untuk development. Lihat [Roadmap and Known Limitations](Roadmap-and-Known-Limitations) untuk daftar lengkap yang masih memblokir.
