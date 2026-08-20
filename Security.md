# Security

Ringkasan `SECURITY-RULES.md` (629 baris, normatif — pakai bahasa WAJIB/DILARANG/SEHARUSNYA/BOLEH dengan level kewajiban nyata). Halaman ini menyaring bagian yang paling sering relevan untuk kerja sehari-hari; untuk kepatuhan penuh (audit, incident response, checklist pre-production), baca dokumen aslinya.

> [!WARNING]
> Kebutuhan bisnis **tidak pernah** jadi alasan melewati kontrol keamanan tanpa persetujuan risiko tertulis.

## Autentikasi

- **Google Sign-In** via Socialite: `state` OAuth diverifikasi, redirect URI harus exact-match HTTPS di luar local, callback mengecek provider user ID + email terverifikasi + status membership, **tidak ada auto-link akun cuma berdasar email**, subject Google (bukan cuma email) yang disimpan.
- ⚠️ **Login lokal/password sebagai fallback**: SECURITY-RULES.md menyebut ini hanya untuk skenario provider Google down, bukan jalur normal. Kenyataannya, App Admin memang membuat user baru langsung dengan password (bukan lewat undangan email) — lihat catatan drift di [Architecture](Architecture#yang-masih-target-belum-terverifikasi-jalan).
- **MFA**: didesain wajib untuk semua akun production (TOTP + recovery code via Fortify minimum, passkey/WebAuthn direkomendasikan terutama untuk role privileged) — status implementasi penuhnya cek [Roadmap](Roadmap-and-Known-Limitations), jangan asumsikan sudah 100% aktif tanpa verifikasi.

## Session

Cookie secure/HTTP-only/SameSite, `SESSION_SECURE_COOKIE=true` di production, rotasi session ID saat login/MFA/perubahan privilege/impersonation, timeout idle+absolute (lebih ketat untuk role privileged), CSRF wajib di semua route mutasi berbasis web.

## Otorisasi (role, ACL, model-level)

Pola lengkapnya ada di [Roles and Permissions](Roles-and-Permissions) — intinya: Policy adalah satu-satunya sumber keputusan level model, permission package tidak pernah menggantikannya, dan setiap model sensitif (Warehouse, User, Item, StockBalance, PurchaseRequest, PurchaseOrder, Return, Approval, Notification, AuditEvent, Attachment, dll.) wajib punya Policy yang mengecek: actor aktif, warehouse aktif, membership aktif, permission, ownership/scope, legalitas transisi status, segregation of duties, kebutuhan step-up, batasan impersonation.

`findOrFail($id)` tanpa scoping tenant + Policy, untuk model tenant, **dilarang**.

## Isolasi tenant

- Konteks tenant selalu dari membership/session, **tidak pernah** dari body request bebas.
- `withoutGlobalScopes()` pada model tenant **dilarang**, kecuali di service platform yang direview & diaudit.
- Queue job wajib men-serialize `warehouse_id` dan memulihkan konteks tenant sebelum query.
- Cache key, lock, rate limiter, broadcast channel, notifikasi, indeks pencarian, path file, idempotency key — **semua** wajib membawa tenant ID.
- Setiap endpoint idealnya punya test: baca/tulis/export/search/notification-link/queue-job lintas tenant harus **ditolak**; akses `super_admin` hanya lewat jalur platform/impersonation yang benar.

## Integritas stok

Ledger append-only, saldo diupdate atomik dalam transaction yang sama (atau dihitung konsisten dari ledger). Read-modify-write tanpa lock/version/atomic SQL **dilarang**. Penyesuaian manual butuh permission khusus + alasan + referensi + audit. Ledger tidak pernah diedit/dihapus — koreksi lewat transaksi pembalik (`REVERSAL`).

## Upload file

Allowlist MIME/ekstensi + verifikasi magic-byte, batas ukuran/jumlah/resolusi, nama file diacak (path dari klien diabaikan), **storage privat saja**, scan malware, foto di-re-encode + EXIF di-strip, SVG/HTML aktif diblokir untuk foto evidence, signed URL TTL pendek dengan pengecekan Policy.

## Audit logging

Daftar panjang event wajib dicatat: login, link/unlink OAuth, siklus MFA, siklus user, perubahan role/permission, impersonation, CUD master data, pergerakan stok, approval/rejection, override duplikat-PR, pembatalan, kirim PO, evidence penerimaan/QC, atribusi/disposisi/penggantian retur, akses file sensitif, export, request/response ML, kegagalan kontrol keamanan. Append-only di level aplikasi, tidak ada UI update/delete. **Tidak pernah** mencatat password/token/recovery code/secret/isi file.

## Secrets

Tidak pernah commit; `.env.example` cuma placeholder; production pakai secret manager; rotasi terjadwal untuk key Google/FCM/S3/DB/Reverb/ML. **Gitleaks scan ini sudah live di CI sungguhan** (`quality` job) — lihat [CI/CD](CI-CD).

## Rate limiting

Limit terpisah untuk login, retry callback OAuth, accept/resend undangan, MFA challenge/recovery, upload, lookup barcode, search/autocomplete, approval/cancellation, export, prediksi ML, mark-all notifikasi — key gabungan user+tenant+IP+endpoint.

## Status checklist keamanan pre-production (§27)

`SECURITY-RULES.md` punya checklist 20 item yang harus lolos semua sebelum production dianggap siap (public-registration off, OAuth terverifikasi, MFA ditegakkan, bootstrap super_admin aman, tenant isolation teruji, upload aman, backup/restore drill lolos, dst. — item terakhir eksplisit **"ML dinonaktifkan sampai fase akhir"**). Checklist ini **belum lengkap** — inilah salah satu alasan production masih **BLOCKED**, lihat [Roadmap and Known Limitations](Roadmap-and-Known-Limitations) untuk daftar itemnya.

## Pola kode yang dilarang keras (contoh literal dari `SECURITY-RULES.md` §28)

```php
Item::findOrFail($id);                              // tanpa scope tenant
$model->update(['status' => $request->status]);     // percaya input klien
Model::create($request->all());
@if($user->isAdmin())                                // otorisasi cuma di Blade
Storage::disk('public')->put(...);                   // evidence di disk publik
Gate::before(fn ($user) => $user->is_super_admin);   // bypass universal
```

Super admin **tidak pernah** dapat bypass universal — perilakunya harus tetap terbatas pada kapabilitas platform atau sesi support eksplisit, dengan step-up, alasan, dan audit.

## Kalau perubahan Anda menyentuh area sensitif

PR yang mengubah autentikasi, otorisasi, resolusi tenant, stok, approval, akses file, impersonasi, atau integrasi ML **wajib** review keamanan eksplisit (`AGENTS.md` §9) — bukan opsional.
