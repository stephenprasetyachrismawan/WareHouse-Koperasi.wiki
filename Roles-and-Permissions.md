# Roles and Permissions

## Model role

**5 role per-warehouse** (`App\Enums\WarehouseRole`, melekat pada `WarehouseMembership`) + **1 flag platform terpisah** (`is_super_admin` di tabel `users`, tidak terikat warehouse manapun):

| Role | Enum case | Untuk siapa |
|---|---|---|
| Super Admin | *(bukan `WarehouseRole` — flag `is_super_admin`)* | Pemilik platform: lifecycle tenant, kesehatan sistem, support |
| App Admin | `AppAdmin` | Administrator warehouse: user, role, pengaturan |
| Kepala Gudang | `KepalaGudang` | Approver: pembelian, pengeluaran, retur, pickup |
| Staff Admin | `StaffAdmin` | Operator: stok, purchase request, verifikasi retur, QC, penyiapan pickup |
| Purchasing | `Purchasing` | Koordinator pengadaan: PO, grouping, penerimaan, supplier |
| Koperasi | `Koperasi` | Pelanggan: request pickup, ajukan retur |

## Pola otorisasi (WAJIB diikuti untuk kode baru)

Empat lapis, semuanya harus ada — **tidak ada yang menggantikan yang lain**:

1. **Middleware** — auth, tenant context aktif, membership aktif.
2. **Form Request** `authorize()` — cek awal + validasi input.
3. **Policy** — **satu-satunya sumber keputusan final** level model. `spatie/laravel-permission`/Gate untuk kapabilitas platform, Policy untuk setiap model bisnis. Package permission **tidak pernah** menggantikan Policy.
4. **Query scoping** — query tenant selalu eksplisit di-scope, tidak mengandalkan default scope saja.

Pola yang **dilarang** (dari `SECURITY-RULES.md` §28, `AGENTS.md` §8):

```php
// DILARANG — tanpa scoping tenant
Item::findOrFail($id);

// DILARANG — percaya input klien untuk field sensitif
$model->update(['status' => $request->status]);
Model::create($request->all());

// DILARANG — otorisasi cuma di Blade
@if($user->isAdmin())

// DILARANG — bypass universal
Gate::before(fn ($user) => $user->is_super_admin ? true : null);
```

## Segregation of duties (WAJIB dites)

- Staff Admin **tidak bisa** approve keputusan yang butuh Kepala Gudang.
- Purchasing **tidak bisa** kirim PO untuk request yang belum di-approve.
- Koperasi **tidak bisa** memutuskan retur.
- App Admin **tidak** otomatis dapat permission transaksi (mengelola user ≠ mengelola stok).
- Pengecualian: Kepala Gudang boleh membuat request yang otomatis approve dirinya sendiri — tapi ini dicatat eksplisit sebagai `Approval(AUTO_APPROVED)`, bukan bypass diam-diam.
- `app_admin` **tidak pernah** bisa memberi role platform (`super_admin`) — itu hanya bisa lewat database langsung.

## Ringkasan hak akses per modul

| Modul | Super Admin | App Admin | Kep. Gudang | Staff Admin | Purchasing | Koperasi |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Manajemen Pengguna | ✓ | ✓ | — | — | — | — |
| Katalog Barang | ✓ | ✓ | Lihat | CRUD | Lihat | — |
| Saldo & Transaksi | ✓ | ✓ | Lihat | CRUD | Lihat | — |
| Request Pickup | ✓ | ✓ | — | — | — | Buat & Lihat |
| Approval Pickup | ✓ | ✓ | Setujui/Tolak | — | — | — |
| Penyiapan Pickup | ✓ | ✓ | — | Siapkan & Fulfill | — | — |
| Purchase Request | ✓ | ✓ | Lihat | Buat & Lihat | Lihat | — |
| Approval Pembelian | ✓ | ✓ | Setujui/Tolak | — | — | — |
| Grouping & PO | ✓ | ✓ | — | — | CRUD | — |
| Receipts & QC | ✓ | ✓ | — | QC | Record | — |
| Retur Barang | ✓ | ✓ | Setujui/Tolak | Verifikasi | — | Buat & Lihat |
| Laporan | — | — | Lihat & Export | Lihat & Export | Lihat & Export | — |

Untuk cara pakai fitur ini dari sudut pandang pengguna, lihat [situs dokumentasi publik](https://stephenprasetyachrismawan.github.io/WareHouse-Koperasi/docs/panduan-pengguna/dashboard-dan-role). Untuk aturan keamanan penuh di balik model ini, lihat [Security](Security).
