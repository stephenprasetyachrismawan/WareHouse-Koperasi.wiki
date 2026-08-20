# Contributing

## Alur branch & pull request

Semua perubahan lewat pull request — **tidak pernah** langsung commit/push ke `main`. `main` diproteksi GitHub ruleset: push langsung dan force-push ditolak, tidak ada bypass actor sama sekali (termasuk admin repo).

```text
branch baru dari main (fix/... atau feat/...)
  → RED: test yang gagal dulu untuk perilaku/bug yang dituju
  → GREEN: implementasi minimal
  → jalankan gate lokal (lihat Testing and Quality)
  → push
  → buka Pull Request
  → tunggu GitHub Actions (lihat CI/CD)
  → semua required check hijau
  → merge lewat PR
```

## Sebelum membuat PR

- Baca dokumen wajib: `PRD.md`, `SECURITY-RULES.md`, `ARCHITECTURE.md` (lihat urutan lengkap di [Agent Prompt](Agent-Prompt) kalau Anda memakai AI coding agent).
- Jalankan gate kualitas lokal dari [Testing and Quality](Testing-and-Quality).
- Untuk perubahan tenant/role/workflow baru, siapkan test sesuai daftar wajib di halaman yang sama.

## Isi PR yang wajib ada

- Requirement/ticket ID
- Kenapa perubahan ini dibutuhkan
- Tenant/role/workflow yang terdampak
- Dampak skema & migrasi
- Dampak keamanan
- Test yang ditambah + command yang dijalankan
- Screenshot (untuk perubahan UI)
- Catatan rollout/rollback
- Risiko yang belum terselesaikan

PR yang mengubah autentikasi, otorisasi, resolusi tenant, stok, approval, akses file, impersonasi, atau ML **wajib** review keamanan eksplisit.

## Menambah dependency

Tidak boleh menambah dependency baru tanpa: kebutuhan jelas di PRD, pemeriksaan kompatibilitas, security review, dan persetujuan maintainer. Lockfile (`composer.lock`, `package-lock.json`) selalu ikut ter-commit.

## Konvensi kode

- PHP: strict types di class proyek, backed enum untuk status/tipe terkontrol, Form Request untuk validasi + otorisasi awal, Actions untuk mutasi, Query Object untuk baca kompleks.
- Hindari repository generik dan service class bernama cuma `Manager`/`Helper`.
- Efek samping eksternal (network call, dsb.) selalu lewat outbox/job setelah commit — **tidak pernah** di dalam DB transaction.

Sebelum finalize perubahan PHP: `vendor/bin/pint --dirty --format agent` (auto-fix format).

## Menambah atau mengubah dokumentasi

Ada tiga tempat, jangan tertukar:

| Tempat | Isi | Cara update |
|---|---|---|
| [Situs dokumentasi publik](https://stephenprasetyachrismawan.github.io/WareHouse-Koperasi/) | Panduan pengguna + panduan developer, MDX, auto-deploy | Edit file di `docs/` pada repo utama, lewat PR biasa — auto-deploy ke GitHub Pages setelah merge ke `main` |
| README.md | Ringkasan proyek, quick start | PR biasa di repo utama |
| Wiki ini | Rujukan teknis developer, cepat diedit | Clone `https://github.com/stephenprasetyachrismawan/WareHouse-Koperasi.wiki.git`, edit, commit, push langsung (wiki tidak mendukung PR review bawaan GitHub) |

## Kerja dengan AI coding agent

Lihat [Agent Prompt](Agent-Prompt) — ada prompt siap pakai yang merangkum semua aturan wajib repo ini supaya agent tidak melanggar tenant isolation, alur approval, atau larangan keamanan lainnya.
