# CI/CD

Rujukan penuh dan mengikat: `CI.md` (integrasi) dan `CD.md` (deployment) di root repo. Halaman ini ringkasannya untuk orientasi cepat.

```mermaid
flowchart TD
    A[PR dibuka] --> B[quality]
    A --> C["integration (PostgreSQL + Redis)"]
    A --> D["image build (no publish)"]
    B --> E{Semua required check hijau?}
    C --> E
    D --> E
    E -- Ya --> F[Merge ke main]
    E -- Tidak --> A
    F --> G["image publish (GHCR)<br/>digest immutable"]
    G --> H["workflow_dispatch<br/>run_deploy=true (manual)"]
    H --> I["deploy-development.sh<br/>via SSH ke VPS"]
    I --> J["wh.stevewithcode.net"]
```

## Required checks

Tiga job ini **wajib hijau** sebelum PR bisa di-merge — nama persis yang dicek GitHub ruleset di `main`, tanpa bypass actor sama sekali (termasuk admin repo):

- **`quality`** — Pint, PHPStan level 7, full test suite, security regression suite (`tests/Feature/Security`, jalan terisolasi lebih dulu), dependency audit (`composer audit`, `npm audit --audit-level=high`), Gitleaks. Jalur SQLite cepat.
- **`integration (PostgreSQL + Redis)`** — full test suite dijalankan ulang di atas PostgreSQL 16 + Redis 7 sungguhan (container ephemeral), bukan SQLite — membuktikan kompatibilitas kode ke arsitektur target tanpa perlu menjalankan PostgreSQL/Redis di VPS development.
- **`image build (no publish)`** — memastikan kedua target Docker image (`runtime`, `web`) benar-benar bisa dibuild, tanpa push kemana pun (`permissions: contents: read` saja).

`image publish (GHCR)` dan `deploy-development` **sengaja bukan required check** — keduanya `skipped` di PR (hanya jalan di `main`/manual dispatch); mensyaratkan check yang selalu skip di PR akan mengunci merge selamanya.

## Setelah merge ke main

- **`image publish (GHCR)`** jalan otomatis, build ulang (murah, pakai BuildKit cache) dan push image dengan digest immutable (`sha256:...`, bukan tag `latest`) ke `ghcr.io/stephenprasetyachrismawan/warehouse-koperasi` (app) dan `-web` (nginx).
- Setiap third-party action di `ci-cd.yml` dipin ke commit SHA penuh (bukan tag mengambang seperti `@v4`) — kebijakan tetap, PR yang mengembalikan tag mengambang dianggap regresi.

## Deploy ke development — manual, bukan otomatis

Deployment **sengaja tidak otomatis saat merge**. Harus dipicu manual: `workflow_dispatch` pada `ci-cd.yml` dengan input `run_deploy=true`, selalu memakai digest image dari **run yang sama** (bukan digest yang dipilih manual):

```text
workflow_dispatch run_deploy=true
  → needs: image-publish (digest dari run ini)
  → deploy-development job (GitHub Environment: development)
  → SSH (secrets DEPLOY_HOST/DEPLOY_USER/DEPLOY_SSH_KEY/DEPLOY_KNOWN_HOSTS)
  → deploy-development.sh di VPS
```

Detail penuh apa yang terjadi di VPS ada di [Deployment](Deployment) dan [Server Provisioning](Server-Provisioning).

## Kalau ada check yang merah

Jangan coba melewati gate-nya — lihat larangan lengkap di [Testing and Quality](Testing-and-Quality). Investigasi log job yang gagal:

```bash
gh run view --job --log-failed
```

Cari akar masalahnya, perbaiki di sumbernya, push lagi, tunggu CI ulang. Contoh nyata: `deploy-development` pernah gagal dengan `error in libcrypto` karena GitHub menghapus newline di akhir secret SSH key tersimpan — solusinya `printf '%s\n'` bukan `printf '%s'` saat menulis secret itu (PR #58), bukan retry membabi buta.

## Kalau PR mengubah infrastruktur

PR yang menyentuh `.github/workflows/**`, `Dockerfile`, `deploy/**`, file compose, health endpoint, strategi registry, kontrak GitHub Environment, transport deployment, atau alur rollback — **wajib** review `CI.md`/`CD.md` di PR yang sama supaya keduanya tidak jadi basi (`AGENTS.md` §12).
