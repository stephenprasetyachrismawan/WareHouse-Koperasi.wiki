# Testing and Quality

## Menjalankan test

Proyek ini pakai [Pest](https://pestphp.com/) di atas PHPUnit. Sebagian besar test Feature test di `tests/Feature/`.

```bash
php artisan test --compact              # seluruh suite
php artisan test --compact --filter=NamaTest   # test tertentu saja
```

## TDD wajib (Red → Green → Refactor)

Semua penambahan fitur dan perbaikan bug **wajib** lewat siklus ini (`AGENTS.md` §5, §11):

1. **RED** — tulis/ubah test di `tests/Feature/` atau `tests/Unit/` untuk perilaku/bug yang dituju. Jalankan, pastikan gagal **karena logika yang memang belum ada** (bukan karena syntax error/setup salah).
2. **GREEN** — implementasikan perubahan sekecil mungkin di `app/`/`routes/`. Jalankan lagi, pastikan lolos bersih.
3. **REFACTOR** — rapikan implementasi tanpa mengubah perilaku, test tetap hijau.

## Test wajib untuk model/endpoint tenant baru

Setiap model atau endpoint tenant baru harus punya test untuk (`AGENTS.md` §6):

- akses diizinkan di warehouse aktif pengguna;
- akses **ditolak** ke warehouse lain (cross-tenant);
- akses **ditolak** kalau membership tidak aktif;
- allow/deny per role (matrix, bukan cuma satu role positif);
- scope route-model-binding;
- perilaku queue/export/file/broadcast kalau relevan;
- percobaan mass-assignment `warehouse_id`, role, status, actor field.

## Perintah kualitas kode

Sebelum membuat PR, jalankan gate ini secara lokal (bukan pengganti CI, tapi menghindari siklus lambat karena baru ketahuan gagal di GitHub Actions — lihat [CI/CD](CI-CD)):

```bash
composer validate --strict
php artisan test
vendor/bin/pint --test      # atau `vendor/bin/pint` untuk auto-fix
vendor/bin/phpstan analyse  # level 7, wajib zero error
npm run build
npm run lint
```

## Larangan keras terkait kualitas gate (dari `CI.md`)

**Tidak pernah**, bahkan demi membuat check hijau:
- membuat PHPStan baseline file untuk menyembunyikan error yang sudah ada;
- menambah `ignoreErrors` untuk membungkam temuan asli;
- menurunkan level PHPStan di bawah 7;
- `continue-on-error: true` pada langkah quality gate mana pun;
- menghapus/skip security regression test;
- menonaktifkan Gitleaks (secret scanner).

Kalau sebuah gate memang salah (false positive nyata), perbaiki secara sempit dan dokumentasikan alasannya di PR yang sama — jangan disiasati di level konfigurasi CI.
