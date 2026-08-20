# Roadmap and Known Limitations

Ringkasan `docs/rekayasa-operasional/production-readiness.md` (sumber penuh, terus diperbarui — halaman wiki ini adalah snapshot untuk orientasi, bukan pengganti).

## Status saat ini

```text
PRODUCTION READINESS: BLOCKED
```

Yang **sudah** hijau: static analysis (PHPStan level 7, 0 error), GitHub CI (`quality` + `integration` dengan PostgreSQL/Redis sungguhan di container ephemeral), dan cutover Docker development pertama (data nyata berhasil dipindah, `APP_KEY` tidak pernah di-regenerate, WebSocket Reverb publik terbukti jalan, rollback Docker-ke-Docker terbukti jalan).

Yang **masih memblokir** production (bukan soal kode, tapi infrastruktur managed yang belum tersedia):

| Blocker | Kenapa |
|---|---|
| Managed PostgreSQL/Redis/object storage | Belum ada akses provider — development masih SQLite (lihat [Deployment](Deployment)) |
| Backup terenkripsi otomatis + alert kegagalan | Belum ada provider/monitoring target terhubung |
| Restore PostgreSQL/object storage production | Cuma pernah didemokan di target disposable, bukan managed production |
| RPO/RTO | Target diusulkan (RPO 15 menit, RTO 60 menit) tapi belum ada sign-off operasional resmi |
| Load/capacity production-like | Baru ada baseline lokal skala kecil (ApacheBench, 200 request, c10) |
| Hostname `wh.stevewithcode.com` | DNS belum resolve (`.net` sudah jalan normal) |
| Konfigurasi production | Runtime masih `APP_ENV=local`, `APP_DEBUG=true`; validator sudah menolak endpoint localhost/disk lokal di mode production |
| **Fase 7 Machine Learning** | **Sengaja dikunci** — tidak boleh mulai sampai fase terakhir yang direncanakan (lihat `BATASAN.md`) |

## Yang eksplisit TIDAK berubah oleh cutover Docker (2026-08-19)

Penutupan gate CI/CD dan cutover Docker development **tidak** mengubah status BLOCKED di atas — itu menutup satu set blocker yang berbeda (static analysis, CI, containerized delivery), bukan blocker infrastruktur managed yang tetap terbuka.

## Drift dokumen desain vs. kenyataan (penting untuk developer baru)

Beberapa hal di `ARCHITECTURE.md`/`SECURITY-RULES.md` adalah **desain target**, bukan status sekarang — jangan asumsikan sudah berjalan tanpa verifikasi:

- PostgreSQL + Redis di runtime → kenyataan: **SQLite** + database-backed cache/queue/session.
- Flow undangan email untuk user baru → kenyataan: App Admin membuat user langsung dengan password.
- MFA wajib untuk semua akun production → belum terverifikasi 100% aktif, cek [Security](Security).
- Predictions/ML → **terkunci total**, `ML_SERVICE_ENABLED` default `false`.

## Kalau Anda mengerjakan sesuatu yang menyentuh salah satu blocker ini

Baca dulu bagian relevan di `docs/rekayasa-operasional/production-readiness.md` dan ADR terkait (`docs/rekayasa-operasional/architecture/0011-managed-production-environment.md`) sebelum mulai — banyak keputusan di sana sudah eksplisit "provider-neutral, menunggu akses eksternal", bukan sesuatu yang bisa diselesaikan murni lewat kode.
