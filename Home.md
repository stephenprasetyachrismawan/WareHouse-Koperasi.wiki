# WareHouse Koperasi — Developer Wiki

**WareHouse Koperasi** adalah aplikasi web multi-tenant (Laravel 13 + Livewire) untuk mengelola stok, pengambilan barang (pickup), pengadaan (procurement), dan retur di gudang koperasi desa. Satu platform bisa melayani banyak koperasi/gudang (*warehouse*) sekaligus, dengan data yang terpisah penuh antar warehouse.

Wiki ini adalah rujukan teknis untuk developer yang mengerjakan repo ini — arsitektur, model data, alur kerja tiap modul, keamanan, testing, CI/CD, dan deployment. Untuk panduan pemakaian aplikasi dari sudut pandang pengguna akhir, lihat situs dokumentasi publik (tautan di bawah).

## Mulai dari sini

| Kalau Anda... | Baca |
|---|---|
| Baru pertama kali fork/clone repo ini, mau jalankan (Docker atau tanpa Docker) | [Getting Started](Getting-Started) |
| Ingin paham struktur & desain sistemnya | [Architecture](Architecture) |
| Perlu tahu detail satu modul (Inventory, Procurement, dst.) | [Domain Modules Reference](Domain-Modules-Reference) |
| Bingung soal role/permission | [Roles and Permissions](Roles-and-Permissions) |
| Mau menulis/menjalankan test | [Testing and Quality](Testing-and-Quality) |
| Mau tahu apa yang membuat PR bisa merge | [CI/CD](CI-CD) |
| Mau tahu bagaimana kode sampai ke server | [Deployment](Deployment) |
| Mau tahu apa saja yang harus disiapkan di VPS dari nol | [Server Provisioning](Server-Provisioning) |
| Perlu paham aturan keamanan wajib | [Security](Security) |
| Mau kontribusi (branch, commit, PR) | [Contributing](Contributing) |
| Kerja bareng AI coding agent di repo ini | [Agent Prompt](Agent-Prompt) |
| Mau tahu apa yang belum selesai/diblokir | [Roadmap and Known Limitations](Roadmap-and-Known-Limitations) |

## Tautan penting

- **Aplikasi (development)**: https://wh.stevewithcode.net
- **Situs dokumentasi publik** (panduan pengguna + panduan developer, Bahasa Indonesia, MDX): https://stephenprasetyachrismawan.github.io/WareHouse-Koperasi/
- **Repo**: https://github.com/stephenprasetyachrismawan/WareHouse-Koperasi
- Dokumen otoritatif di root repo (halaman wiki ini meringkas, bukan menggantikan): `PRD.md`, `ARCHITECTURE.md`, `SECURITY-RULES.md`, `UI-RULES.md`, `BATASAN.md`, `AGENTS.md`, `CI.md`, `CD.md`

## Cara membaca wiki ini

Beberapa dokumen sumber di repo ini (`ARCHITECTURE.md`, `SECURITY-RULES.md`) bersifat **normatif/target** — menjelaskan bagaimana sistem *seharusnya* dibangun, bukan selalu laporan status "ini yang sedang berjalan sekarang". Di halaman-halaman berikut, klaim yang masih berupa target/belum terverifikasi ditandai eksplisit ⚠️ **(target, belum berjalan)**, supaya Anda tidak salah asumsi. Contoh paling penting: dokumen desain menyebut PostgreSQL + Redis, tapi runtime development yang benar-benar jalan sekarang memakai **SQLite** — lihat [Deployment](Deployment).
