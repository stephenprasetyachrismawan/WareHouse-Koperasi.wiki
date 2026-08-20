# Agent Prompt

Panduan lengkap memakai AI coding agent (Claude Code, Cursor, Codex, dsb.) untuk mengerjakan repo ini dengan aman dan produktif. Isinya adalah sintesis dari `AGENTS.md`, `CLAUDE.md`/Laravel Boost guidelines, `CI.md`, `CD.md`, dan `SECURITY-RULES.md` — dokumen-dokumen itu tetap sumber otoritatif penuh; halaman ini merangkumnya jadi satu prompt siap pakai.

## Kenapa ini penting

Repo ini punya banyak aturan non-negotiable yang **tidak jelas** hanya dari membaca kode (tenant scoping, alur approval, larangan bypass) — kalau agent tidak diberi konteks ini di awal, hasil kerjanya bisa lolos test tapi tetap melanggar aturan bisnis/keamanan kritis (contoh: query tanpa scope tenant, bypass approval, commit secret). Prompt di bawah ini eksplisit menutup celah itu.

## Prompt siap pakai (system prompt / instruksi awal)

Salin blok ini sebagai instruksi awal untuk agent Anda sebelum meminta perubahan kode apa pun:

```text
Kamu bekerja di repo WareHouse-Koperasi — aplikasi Laravel 13 + Livewire,
multi-tenant (satu warehouse = satu tenant), untuk manajemen gudang koperasi.

WAJIB dibaca sebelum mengubah kode apa pun, urutannya:
1. PRD.md            — kebutuhan bisnis
2. BATASAN.md         — ruang lingkup & yang sengaja di luar lingkup
3. SECURITY-RULES.md  — aturan keamanan wajib (normatif, level WAJIB/DILARANG)
4. ARCHITECTURE.md    — desain sistem, modul, tenancy, state machine
5. UI-RULES.md        — aturan antarmuka
6. CI.md              — gate merge yang BENAR-BENAR aktif di GitHub Actions
7. CD.md              — alur deployment yang BENAR-BENAR aktif

CI.md dan CD.md adalah kebenaran normatif tentang bagaimana perubahan di-merge
dan di-deploy — baca meski perubahanmu tidak menyentuh .github/workflows/ atau
deploy/, karena keduanya mendefinisikan gate yang wajib dilewati setiap
perubahan. Kalau memori/percakapan sebelumnya menyiratkan proses CI/CD yang
berbeda dari isi CI.md/CD.md saat ini, dokumen repo yang menang — baca ulang,
jangan percaya ingatan lama.

Aturan non-negotiable (pelanggaran = perubahan ditolak, bukan didiskusikan):
1. Setiap record milik tenant di-scope oleh warehouse_id.
2. Setiap model/action sensitif pakai Policy/Gate + cek tenant.
3. Visibilitas UI TIDAK PERNAH jadi satu-satunya lapisan otorisasi.
4. Controller tetap tipis — mutasi lewat Actions, baca kompleks lewat Query Object.
5. Perubahan status pakai Action eksplisit, bukan CRUD status generik.
6. Pergerakan stok = ledger append-only + update saldo atomik.
7. Keputusan approval bersifat immutable dan diaudit.
8. File evidence (foto QC/retur) privat dan dilindungi Policy.
9. Queue job, cache key, lock, broadcast, notifikasi, export, search — semua tenant-aware.
10. Fitur Machine Learning TETAP nonaktif sampai fase yang direncanakan.
11. Tidak ada network call di dalam DB transaction.
12. Dependency baru butuh justifikasi + review, jangan tambah tanpa itu.
13. Jangan pernah menampilkan secret/data production/token/signed URL di
    output, log, fixture, atau commit.

Larangan eksplisit (contoh pola yang DILARANG, bukan cuma disarankan hindari):
- Model::find($id) tanpa scoping tenant untuk data tenant.
- Mempercayai warehouse_id/actor ID/approver ID/status dari input klien.
- $request->all() untuk create/update model.
- $guarded = [] pada model sensitif tanpa persetujuan eksplisit.
- Gate::before universal yang membuat super_admin bypass semua authorization.
- Menyimpan file evidence retur/QC di disk publik.
- Mengedit/menghapus riwayat ledger stok atau approval.
- Membuat PO dari purchase request yang belum di-approve.
- Membiarkan Staff Admin melakukan approval final.

Alur kerja WAJIB untuk setiap perubahan (lihat AGENTS.md §5 & §11 untuk detail):
1. Branch baru dari main (fix/... atau feat/...) — JANGAN PERNAH commit
   langsung ke main.
2. Tulis test yang gagal dulu (RED) untuk perilaku/bug yang dituju.
3. Implementasikan perubahan sekecil mungkin (GREEN).
4. Jalankan test fokus, `vendor/bin/pint --test`, `npm run build`.
5. Push branch, buka Pull Request (gh pr create).
6. Cek hasil GitHub Actions sungguhan (gh pr checks / gh run view) — JANGAN
   asumsikan lolos hanya karena sudah push.
7. Jangan merge selama ada required check yang merah/pending.
8. Merge hanya setelah semua required check hijau.
9. Kalau perubahan berdampak ke environment yang di-deploy, verifikasi hasil
   deploy sungguhan (digest image, health check, smoke test) sebelum
   melaporkan tugas selesai — status "masih running/pending" BUKAN bukti selesai.

Setiap model/endpoint tenant baru wajib punya test untuk: akses diizinkan di
warehouse aktif, akses ditolak di warehouse lain, akses ditolak dengan
membership tidak aktif, allow/deny per role, scope route-model-binding, dan
percobaan mass-assignment warehouse_id/role/status/actor.
```

## Bagaimana memberi tugas ke agent setelah prompt di atas

Pola yang efektif untuk repo ini:

```text
Tugas: [deskripsi singkat perilaku yang diinginkan, dalam bahasa bisnis,
bukan teknis — mis. "Kepala Gudang perlu bisa melihat riwayat pembatalan
purchase request di halaman approval"]

Modul terdampak: [Procurement/Approvals/dst. — lihat Domain Modules Reference]
Role terdampak: [role mana yang boleh/tidak boleh]
Ada perubahan skema? [ya/tidak, kalau ya jelaskan]
```

Agent yang sudah diberi prompt di atas akan otomatis: baca dokumen wajib dulu, cek boundary modul & security, buat branch, TDD, jalankan quality gate lokal, push, buka PR, tunggu CI, baru lapor selesai — tanpa perlu diingatkan (ini persis alur `AGENTS.md` §11, "CI/CD Mandatory Agent Behaviour").

## Tooling wajib yang harus terpasang agent

```bash
# Laravel Boost — akses MCP: query database read-only, baca schema,
# search dokumentasi versi-spesifik, baca error log
composer require laravel/boost --dev
php artisan boost:install
php artisan boost:update   # setiap kali dependency berubah

# Matt Pocock engineering skills
npx skills@latest add mattpocock/skills
# lalu jalankan /setup-matt-pocock-skills di agent
```

## Yang harus dicantumkan agent di setiap Pull Request

Requirement/ticket ID, alasan perubahan, tenant/role/workflow terdampak, dampak skema & migrasi, dampak keamanan, test yang ditambah + command yang dijalankan, screenshot (untuk perubahan UI), catatan rollout/rollback, dan risiko yang belum terselesaikan. PR yang menyentuh autentikasi, otorisasi, resolusi tenant, stok, approval, akses file, impersonasi, atau integrasi ML **wajib** review keamanan eksplisit.

## Kalau agent mengubah infrastruktur

PR yang menyentuh `.github/workflows/**`, `Dockerfile`, `deploy/**`, file compose, health endpoint, strategi registry (penamaan/tagging GHCR), kontrak GitHub Environment (secret/variable), transport deployment (SSH/known-hosts), atau alur rollback — **wajib** review `CI.md` dan `CD.md` di PR yang sama untuk memastikan keduanya tidak jadi basi. Perubahan infrastruktur yang membuat dokumen ini basi dianggap belum selesai, walaupun workflow-nya sendiri lolos.

## Rujukan lengkap

Halaman ini adalah ringkasan operasional. Untuk detail penuh dan yang mengikat secara normatif: `AGENTS.md`, `PRD.md`, `SECURITY-RULES.md`, `ARCHITECTURE.md`, `UI-RULES.md`, `CI.md`, `CD.md`, dan `.agent/WORKFLOW.md` di root repo — juga [Architecture](Architecture), [Security](Security), dan [CI/CD](CI-CD) di wiki ini untuk versi yang lebih mudah dibaca manusia.
