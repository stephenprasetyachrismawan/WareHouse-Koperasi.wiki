# Domain Modules Reference

Peta praktis: untuk tiap modul bisnis, di mana kode nyatanya berada. Untuk konsep/desain di baliknya, lihat [Architecture](Architecture); untuk cara pakai fiturnya sebagai end user, lihat [situs dokumentasi publik](https://stephenprasetyachrismawan.github.io/WareHouse-Koperasi/docs/panduan-pengguna/pendahuluan).

:::note
Path di bawah adalah yang sudah dikonfirmasi ada di kode saat wiki ini ditulis. Kalau ada yang meleset karena kode sudah berubah, `app/Enums/`, `app/Livewire/`, dan `app/Actions/` tetap tempat pertama untuk dicek ulang.
:::

## Inventory (Katalog & Stok)

- **Enums**: `ItemStatus`, `MovementType` (`OPENING_BALANCE`, `MANUAL_ADJUSTMENT_IN`, `MANUAL_ADJUSTMENT_OUT`, `RECEIPT`, `PICKUP_ISSUE`, `RETURN_DISPOSAL`, `REPLACEMENT_ISSUE`, `REVERSAL`)
- **Livewire**: `Inventory/Items/Index`, `Inventory/Stock/Overview`, `Inventory/Stock/Movement`, `Inventory/Locations/Index`, `Inventory/Suppliers/Index`
- **Command**: `php artisan stock:reconcile` — lihat [Architecture § Stock architecture](Architecture#stock-architecture-ledger)

## Pickup

- **Enum**: `PickupRequestStatus` (`Draft`, `Submitted`, `Checked`, `Prepared`, `Backordered`, `WaitingApproval`, `Approved`, `Rejected`, `ReadyForPickup`, `Completed`, `Cancelled`)
- **Livewire**: komponen create/request di sisi Koperasi, antrean persetujuan Kepala Gudang, penyiapan & fulfill Staff Admin

## Procurement

- **Enums**: `PurchaseRequestStatus`, `PurchaseRequestUrgency` (`Low`/`Normal`/`High`/`Emergency`), `PurchaseOrderStatus`, `GoodsReceiptStatus`, `QualityInspectionResult` (PASS/FAIL), `QualityInspectionCondition`, `CancellationRequestStatus` (`PENDING`/`APPROVED`/`REJECTED`), `DeliveryStatus`
- **Livewire**: `Procurement/Create` (buat PR), `Procurement/Show` (detail PR + tombol Request Cancellation), `Procurement/ApprovalInbox` (dua tab: purchase requests menunggu approval, dan cancellations), `Procurement/GroupingWorkspace`, `Procurement/QcQueue`
- **Actions penting**: `CompleteQualityInspectionAction` (PASS → stok masuk, FAIL → tidak), `RequestPurchaseCancellationAction`, `DirectCancelPurchaseRequestAction`, `ApprovePurchaseCancellationAction`, `RejectPurchaseCancellationAction`
- **Controller**: `QualityInspectionEvidenceController` — serve foto evidence QC (autentikasi, bukan disk publik)

## Returns

- **Enums**: `ReturnStatus` (`Submitted`, `AdminVerified`, `WaitingApproval`, `Approved`, `Rejected`, `ReplacementPending`, `ReadyForRepickup`, `Completed`), `ReturnReasonCode` (Barang Rusak/Cacat/Salah Kirim/Lainnya), `ReturnFaultAttribution`
- **Livewire**: `Returns/Create`, `Returns/VerificationQueue` (Staff Admin), `Returns/ApprovalQueue` (Kepala Gudang), `Returns/ReplacementTasksQueue`, `Returns/Show`
- **Action penting**: `PrepareReplacementPickupAction` — orkestrasi penggantian barang otomatis (cek stok pengganti → buat pickup pengganti atau purchase request baru)
- **Controller**: `ReturnEvidenceController` — serve foto evidence retur

## Approvals

Bukan modul dengan UI-nya sendiri — model `Approval` dipakai lintas modul (Pickup, Procurement, Returns, Cancellation) dengan struktur snapshot yang sama. Lihat [Architecture § Approval architecture](Architecture#approval-architecture).

## Notifications

- **Enum**: `NotificationType` (termasuk case `Invitation` — ada di enum tapi belum terhubung ke UI undangan email nyata, lihat [Roadmap](Roadmap-and-Known-Limitations))
- **Livewire**: `Notifications/Inbox`
- **Controller**: `NotificationDeepLinkController` — klik notifikasi (inbox maupun push) langsung ke halaman detail record terkait

## Reports (Laporan)

- **Enum**: `OperationalReportType`, `ReportExportStatus` (Pending/Completed/Failed — proses export berjalan async)
- **Action**: `CreateOperationalReportExportAction` — generate file **CSV** (`fputcsv`, bukan Excel/PDF)
- **Controller**: `DownloadReportExportController`

## IdentityAccess (User & Auth)

- **Enum**: `WarehouseRole` — **5 case**: `AppAdmin`, `KepalaGudang`, `StaffAdmin`, `Purchasing`, `Koperasi`. `super_admin` **bukan** case di enum ini — itu flag boolean terpisah (`users.is_super_admin`) yang independen dari warehouse membership manapun.
- **Controller**: `Auth/SocialiteController` — `redirectToGoogle()` (dengan filter Sec-Purpose untuk mencegah race speculative-prefetch, dan `prompt=select_account` supaya account picker selalu muncul), `handleGoogleCallback()`, alur setup company untuk user baru
- **Livewire**: `Company/Users/Create` — App Admin membuat user baru langsung dengan nama/email/password (bukan lewat undangan email)
- **Policy**: `UserPolicy`

Untuk detail role & permission matrix lengkap, lihat [Roles and Permissions](Roles-and-Permissions).
