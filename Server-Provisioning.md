# Server Provisioning (VPS Development)

Runbook ini mendokumentasikan **apa saja yang harus ada/dilakukan di VPS** supaya `wh.stevewithcode.net` benar-benar bisa menerima deploy dari GitHub Actions dan melayani traffic — sesuai kondisi yang **benar-benar berjalan sekarang** (diverifikasi langsung di server, bukan diasumsikan dari dokumen desain). Ini bukan panduan untuk dev lokal — untuk itu lihat [Getting Started](Getting-Started).

Prinsip inti (lihat `CD.md`): **GitHub yang build, VPS cuma jalankan.** VPS ini tidak pernah `git clone`, `composer install`, `npm run build`, atau `docker build` sebagai bagian dari deployment normal — semua itu sudah selesai di GitHub Actions sebelum image sampai ke VPS.

## 1. Sistem operasi & Docker

- OS: **Amazon Linux 2023**.
- **Docker Engine** terinstall dan berjalan sebagai service (`systemctl enable/start docker`) — bukan Docker Desktop, bukan Sail.
- **Docker Compose v2** (plugin `docker compose`, bukan binary `docker-compose` v1 yang terpisah).

## 2. User `deploy`

Deployment tidak berjalan sebagai `root` atau user login utama. Ada user khusus:

```bash
sudo useradd -m deploy
sudo usermod -aG docker deploy
```

User `deploy` harus ada di grup `docker` supaya bisa menjalankan `docker compose` tanpa `sudo` (GitHub Actions SSH masuk sebagai user ini, bukan interaktif — tidak ada TTY untuk prompt password sudo).

## 3. Struktur direktori `/srv/warehouse-koperasi`

```text
/srv/warehouse-koperasi/
└── deploy/                    # dimiliki user `deploy`, mode 750
    ├── .env                   # SECRET — dibuat manual sekali, tidak pernah di-commit
    ├── .deploy.lock           # flock lock file, dibuat otomatis oleh deploy-development.sh
    ├── compose.yaml           # disalin dari deploy/compose.yaml repo ini
    ├── deploy-development.sh  # disalin dari deploy/ repo ini
    ├── rollback-development.sh
    ├── current-digest.env     # ditulis otomatis tiap deploy sukses
    ├── previous-digest.env    # ditulis otomatis sebelum tiap deploy
    └── sqlite-backups/        # backup SQLite otomatis, dibuat sebelum tiap migrasi
```

Setup awal (sekali saja, sebelum deploy pertama):

```bash
sudo mkdir -p /srv/warehouse-koperasi/deploy/sqlite-backups
sudo chown -R deploy:deploy /srv/warehouse-koperasi/deploy
sudo chmod 750 /srv/warehouse-koperasi/deploy
```

Lalu, sebagai user `deploy`, salin `deploy/compose.yaml`, `deploy/deploy-development.sh`, dan `deploy/rollback-development.sh` dari repo ini ke `/srv/warehouse-koperasi/deploy/`, dan buat `.env` di lokasi yang sama berisi isian nyata dari `.env.docker.example` (lihat [Getting Started § Opsi B](Getting-Started#opsi-b--dengan-docker) untuk daftar variabelnya — **`APP_KEY`, `REVERB_APP_SECRET`, `GOOGLE_CLIENT_SECRET` di sini harus nilai production/development sungguhan, bukan placeholder**, dan file ini tidak pernah masuk Git).

> [!WARNING] Jebakan volume Docker
> Docker menyimpan SQLite di named volume `warehouse-koperasi-sqlite`, mount ke `storage/database` (bukan `database/` — direktori itu sudah berisi file migrasi bawaan image, kalau volume di-mount langsung ke situ akan menimpanya). Volume baru yang dibuat Docker root directory-nya sendiri juga harus di-`chown` ke user yang menjalankan `php-fpm` di dalam container, atau SQLite akan gagal menulis (`readonly database`) — bukan cukup `chown` filenya saja.

## 4. Cloudflare Tunnel (`cloudflared`)

Traffic publik masuk lewat **Cloudflare Tunnel**, bukan port yang dibuka langsung ke internet — `deploy/compose.yaml` sengaja mem-publish port `web` (8000) dan `reverb` (8080) hanya ke `127.0.0.1`.

- Binary: `/usr/local/bin/cloudflared`, dijalankan sebagai systemd service `cloudflared.service`.
- Tunnel ini **token-based** (dikelola dari Cloudflare dashboard, bukan config lokal murni) — service-nya jalan dengan `--token-file`, bukan token di argumen langsung:

```ini
# /etc/systemd/system/cloudflared.service
[Service]
ExecStart=/usr/bin/cloudflared --no-autoupdate --config /etc/cloudflared/config.yml tunnel run --token-file /etc/cloudflared/token
Restart=on-failure
```

- **Urutan ingress rule penting**: rule path-specific (`^/(app|apps)(/.*)?$` → port 8080, untuk WebSocket Reverb) harus terdaftar **sebelum** rule catch-all hostname (→ port 8000) untuk hostname yang sama — kalau terbalik, catch-all akan menelan semua request termasuk yang harusnya ke Reverb, dan handshake WebSocket gagal dengan 502 di edge Cloudflare. Ini pernah jadi bug nyata saat cutover pertama.
- Karena tunnel ini token-based, ingress rule yang **benar-benar berlaku** bisa jadi dikelola dari Cloudflare dashboard/API, bukan murni dari `/etc/cloudflared/config.yml` lokal — kalau perilakunya tidak sesuai file config, cek juga dashboard, dan gunakan `journalctl -u cloudflared -f` untuk verifikasi ingress mana yang benar-benar dipakai.
- `REVERB_ALLOWED_ORIGINS` di `.env` **wajib host-only, tanpa skema** (`wh.stevewithcode.net`, bukan `https://wh.stevewithcode.net`) — Reverb membandingkannya dengan `parse_url($originHeader, PHP_URL_HOST)`, yang tidak pernah mengandung skema.

## 5. Kredensial di GitHub (Environment `development`)

Deploy dipicu dari GitHub Actions (`workflow_dispatch` di `ci-cd.yml` dengan `run_deploy=true`), lewat GitHub **Environment** bernama `development` yang menyimpan 4 secret berikut (nilai sungguhan diisi lewat Settings → Environments → development → Secrets, bukan lewat repo ini):

| Secret | Isi |
|---|---|
| `DEPLOY_HOST` | Hostname/IP VPS ini |
| `DEPLOY_USER` | `deploy` |
| `DEPLOY_SSH_KEY` | Private key SSH untuk login sebagai `deploy` — **tulis dengan `printf '%s\n'`, bukan `printf '%s'`**, saat menyimpannya; GitHub men-strip newline di akhir secret yang tersimpan, dan parser kunci OpenSSH butuh newline itu (`error in libcrypto` kalau hilang) |
| `DEPLOY_KNOWN_HOSTS` | Output `ssh-keyscan` untuk host ini, supaya `ssh` di runner tidak menolak host key yang belum dikenal |

Ada satu repository **variable** (bukan secret, karena memang public-facing) bernama `REVERB_APP_KEY` — dipakai sebagai Docker build ARG saat build image, jadi otomatis ter-bundle ke frontend build.

## 6. Deploy pertama kali

Setelah langkah 1–5 selesai:

1. Pastikan `.env` di `/srv/warehouse-koperasi/deploy/` sudah lengkap dan benar (`APP_KEY` di-generate sekali via container sementara, lihat [Getting Started § B.4](Getting-Started#b4-generate-app_key-lalu-jalankan) sebagai referensi caranya, tapi jalankan terhadap image sungguhan bukan build lokal).
2. Jalankan workflow `ci-cd.yml` lewat `workflow_dispatch` dengan `run_deploy=true` (lihat [CI/CD](CI-CD)) — ini otomatis: build+publish image ke GHCR → SSH ke VPS → `docker compose pull` → backup SQLite → `migrate --force` → `docker compose up -d` → health check (`/health/live`, `/health/ready`) → smoke test homepage.
3. Verifikasi manual sekali: `docker compose -f /srv/warehouse-koperasi/deploy/compose.yaml ps` (semua container `Up`), dan buka `https://wh.stevewithcode.net` di browser.

Detail lengkap tiap langkah otomatis di atas ada di [Deployment](Deployment) dan `CD.md`.

## 7. Yang sengaja TIDAK ada di server ini

- Tidak ada PHP/Composer/Node terinstall native di VPS — semuanya di dalam image Docker.
- Tidak ada PostgreSQL/Redis terinstall — development runtime pakai SQLite + database-backed cache/queue/session (lihat [Deployment](Deployment)).
- Tidak ada reverse proxy (nginx/Caddy) yang mendengarkan di port publik 80/443 di level OS — itu peran Cloudflare Tunnel.
- Sejak orchestrator tooling lama dihapus dari repo, tidak ada lagi proses/skrip khusus yang harus dijalankan manual untuk deploy — semuanya lewat GitHub Actions.
