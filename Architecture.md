# Architecture

Ringkasan arsitektur teknis WareHouse Koperasi. Sumber otoritatif penuh: `ARCHITECTURE.md` di root repo — halaman ini meringkas isinya dengan bahasa yang lebih mudah diikuti, dan **menandai eksplisit mana yang target desain vs. yang sudah benar-benar berjalan**.

:::warning Dokumen desain vs. kenyataan
`ARCHITECTURE.md` dan `SECURITY-RULES.md` bersifat **normatif** — cetak biru bagaimana sistem seharusnya dibangun. Sebagian sudah 100% berjalan (tenancy, stock ledger, state machine, struktur kode), sebagian masih **target** yang belum sepenuhnya terverifikasi jalan (PostgreSQL/Redis di runtime, MFA wajib untuk semua akun, flow undangan email, ML). Setiap bagian di bawah ditandai statusnya.
:::

## Modular monolith

Satu aplikasi Laravel, bukan microservices — tapi disusun sebagai modul dengan tanggung jawab jelas:

| Modul | Tanggung jawab |
|---|---|
| **Platform** | Provisioning/suspend warehouse, penunjukan app admin, support/impersonation, kesehatan sistem |
| **IdentityAccess** | Login (Google OAuth), user/session/device, membership, role/permission |
| **Warehouses** | Profil warehouse, tenant context, timezone, pengaturan tenant |
| **Catalog** | Master barang, barcode, satuan, lokasi, supplier, parameter stok minimum |
| **Inventory** | Ledger stok, saldo stok, scan in/out, stok kritis, backorder, rekonsiliasi |
| **Procurement** | Purchase request, deteksi duplikat, batching/grouping, pembatalan, PO, penerimaan & QC |
| **Pickup** | Permintaan Koperasi, cek ketersediaan stok, penyiapan, rilis approval, jadwal, penyelesaian |
| **Returns** | Pengajuan, verifikasi, atribusi kesalahan, disposisi, penggantian, repickup |
| **Approvals** | Entitas approval generik lintas modul, mesin keputusan, transisi status |
| **Notifications** | Inbox, broadcast web, push, preferensi, device token |
| **Audit** | Event audit append-only, event keamanan, log akses |
| **Predictions** | ⚠️ **(target, belum berjalan)** — integrasi ML, terkunci sampai fase terakhir (lihat [Roadmap](Roadmap-and-Known-Limitations)) |

### Struktur kode (`app/`)

```text
app/
├── Actions/{IdentityAccess,Inventory,Procurement,Pickup,Returns,Predictions}/
├── Domain/{Modul}/{Enums,Events,Exceptions,Queries,ValueObjects}/
├── Http/{Controllers,Middleware,Requests}/
├── Livewire/          # komponen UI per fitur
├── Models/
├── Policies/          # satu-satunya sumber keputusan otorisasi level model
├── Providers/
└── Enums/
```

Aturan struktur (WAJIB, dari `ARCHITECTURE.md` §6):
- **Controller = orkestrasi HTTP saja.** Logika mutasi ada di **Actions** (satu class = satu use case mutasi). Logika baca kompleks (dashboard, laporan) ada di **Query Object**.
- **Policy = satu-satunya sumber keputusan otorisasi level model.** Form Request menangani validasi + otorisasi awal, tapi keputusan final tetap di Policy.
- Repository generik per-model **dilarang** — repository hanya kalau memang ada batas persistensi/query kompleks yang nyata.
- Domain event mengumumkan fakta setelah state berubah; Listener/Job menangani efek samping asinkron.

## Tenancy

Tenant = **Warehouse**. Setiap `User` terhubung ke satu atau lebih `Warehouse` lewat `WarehouseMembership`.

- **Resolusi tenant aktif**: user dengan satu membership langsung memakainya; user multi-warehouse memilih warehouse aktif setelah login. ID tenant aktif disimpan **di session sisi server**, diverifikasi ulang terhadap membership di setiap request — parameter warehouse ID di route/URL **tidak pernah** jadi otoritas tunggal.
- **Scoping database**: setiap tabel milik tenant punya kolom `warehouse_id`. Ada trait tenant-aware yang menyediakan default scope + guard saat create — tapi **Policy tetap wajib dicek terpisah**, scope bukan satu-satunya kontrol. Contoh unique constraint komposit: `(warehouse_id, barcode)`, `(warehouse_id, item_code)`, `(warehouse_id, po_number)`.
- Super Admin beroperasi di konteks platform terpisah — untuk menyentuh data tenant butuh sesi impersonation/support eksplisit, bukan akses langsung.
- File evidence disimpan dengan path ber-prefix warehouse: `warehouses/{warehouse_uuid}/qc/{tahun}/{uuid}.jpg`.

## Data model

- **Identifier**: UUID/ULID untuk apa pun yang public-facing; PK numerik internal boleh kalau tidak pernah diekspos. Nomor yang mudah dibaca manusia (`PR-2026-000123`) di-generate per-warehouse.
- **Timestamp**: disimpan UTC.
- **Soft delete**: master data boleh diarsipkan kalau relasi historisnya harus tetap ada. **Ledger stok, approval, audit, dan transaksi terminal TIDAK PERNAH dihapus.** Suspend user lebih disukai daripada delete.
- **Quantity**: presisi desimal kalau satuannya bisa pecahan, integer kalau semua satuan bulat — keputusan eksplisit per satuan.

## Stock architecture (ledger)

`StockTransaction` = ledger append-only (sumber kebenaran historis). `StockBalance` = saldo materialized untuk baca cepat.

Urutan tiap pergerakan stok: verifikasi actor → validasi item/tenant → mulai transaction → lock/atomic update baris saldo → append ke ledger → update saldo → update state request/receipt → append outbox/audit → commit.

Tipe pergerakan (enum): `RECEIPT`, `PICKUP_ISSUE`, `RETURN_DISPOSAL` (tidak menambah stok, audit-only), `REPLACEMENT_ISSUE`, `MANUAL_ADJUSTMENT_IN`, `MANUAL_ADJUSTMENT_OUT`, `REVERSAL`, `OPENING_BALANCE`. Retur yang di-approve **tidak** membuat movement `RECEIPT`.

**Rekonsiliasi** (`php artisan stock:reconcile`): job terjadwal membandingkan `SUM(ledger)` vs `stock_balances.quantity` — kalau tidak cocok, memicu alert, **tidak pernah otomatis dikoreksi diam-diam**.

## State machine per workflow

**Purchase Request**:
```text
Draft → WaitingApproval → {Approved | Rejected}
Approved → PoCreated → PoSent → GoodsReceived → Completed
```
Pembatalan hanya boleh sebelum PO dikirim (`Draft`/`WaitingApproval`/`Approved`/`PoCreated` → `Cancelled`). Request langsung dari Kepala Gudang: `Draft → Approved` otomatis + record `Approval(AUTO_APPROVED)`.

**Pickup Request**:
```text
Submitted → Checked → {Prepared | Backordered}
Backordered → Prepared (begitu stok tersedia)
Prepared → WaitingApproval → {Approved | Rejected}
Approved → ReadyForPickup → Completed
```

**Return**:
```text
Submitted → AdminVerified → WaitingApproval → {Rejected | Approved}
Approved → ReplacementPending → ReadyForRepickup → Completed
```

*(Catatan: nama status persis di atas mengikuti `ARCHITECTURE.md`; nilai enum PHP sungguhan ada di `app/Enums/*Status.php` — cek file itu kalau butuh nilai string enum yang literal, jangan asumsikan casing di atas identik 1:1.)*

## Transaksi, idempotency, concurrency

- **Wajib dalam satu DB transaction**: aktivasi membership, perubahan role + audit, pergerakan stok + saldo + state, keputusan approval + transisi + audit/outbox, pembuatan PO dari grouped request, penerimaan + QC + stok masuk, approval retur + disposisi + penggantian, penyelesaian pickup + stok keluar. **Aturan keras: tidak ada network call di dalam DB transaction** — efek eksternal lewat outbox/job setelah commit.
- **Idempotency**: wajib untuk approve/reject, kirim PO, submit penerimaan, penyelesaian pickup, approval retur, pembuatan penggantian — key di-scope ke tenant + actor + operasi.
- **Optimistic concurrency**: record workflow punya kolom `version` atau compare-and-set status:
  ```sql
  UPDATE purchase_requests
  SET status = 'APPROVED', version = version + 1
  WHERE id = ? AND warehouse_id = ? AND status = 'WAITING_APPROVAL' AND version = ?;
  ```
  Nol baris terpengaruh = konflik/data basi.

## Approval architecture

Approval adalah record terpisah (bukan kolom status di entitas lain), snapshot field: `approval_type, approvable_type, approvable_id, warehouse_id, requested_by, approver_id, status, reason, requested_at, decided_at, source_version, auto_approved, impersonator_id`. Action `Approve*` selalu: cek Policy → cek approver + segregation-of-duties → cek status entitas legal → tulis keputusan → jalankan transisi → tulis audit/outbox → kirim notifikasi setelah commit.

## Notifications

- **Inbox persisten** jadi sumber kebenaran (bukan cuma toast yang hilang).
- **Channel**: `database` (inbox, semua notifikasi), `broadcast` (update real-time via Reverb), `push` (penting, terutama ke Kepala Gudang), `email` (fallback tertentu).
- **Outbox pattern**: transaksi bisnis menulis `OutboxMessage`, worker terpisah memproses dispatch — supaya efek samping (push/email/broadcast) tidak pernah terkirim sebelum transaction DB yang memicunya benar-benar commit. Consumer outbox harus idempotent dengan retry/dead-letter.

## Real-time (Laravel Reverb)

Event di-broadcast **setelah commit**, ke private channel per-tenant/per-user (contoh: `private-warehouse.{uuid}.approvals`, `private-user.{uuid}.notifications`). UI tidak pernah menganggap payload event itu sendiri sebagai sumber kebenaran — begitu event diterima, UI reload data yang relevan. Detail jaringan Reverb (internal vs public-facing) ada di [Deployment](Deployment).

## File architecture

Upload evidence (foto QC, foto retur) melalui alur: request upload → backend otorisasi + buat record `Attachment` pending → upload ke storage **privat** → verifikasi/scan → status jadi `READY` → baru bisa dipakai workflow. File tidak pernah di disk publik.

## Yang masih target (belum terverifikasi jalan)

- **PostgreSQL + Redis** sebagai runtime — development yang sungguhan jalan sekarang pakai **SQLite** + cache/queue/session database-backed (CI menjalankan test suite terhadap PostgreSQL/Redis di container ephemeral untuk membuktikan kompatibilitas ke depan, tapi itu bukan runtime yang di-deploy). Lihat [Deployment](Deployment).
- **Flow undangan email** untuk pembuatan user baru — kenyataannya App Admin membuat user langsung dengan password lewat menu Manajemen Pengguna, tidak ada link undangan yang diklik user baru.
- **MFA wajib untuk semua akun production** — lihat status sebenarnya di [Security](Security) dan [Roadmap](Roadmap-and-Known-Limitations).
- **Predictions/ML** — terkunci sepenuhnya sampai fase terakhir, `ML_SERVICE_ENABLED` default `false`.
