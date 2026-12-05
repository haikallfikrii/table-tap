# Sejarah order & retention pakej

Owner/kasir lihat sejarah di `admin/owner/history.php`. Label retention datang dari `packages.retention_days` (join melalui `findShopById`).

## Purge

`purgeExpiredOrderHistory()` dalam `includes/shop.php` padam order yang:

- `status_bayar = lunas`
- `status_order` dalam `selesai` atau `dibatalkan`
- `waktu_order` lebih lama daripada `retention_days`

Shop dengan `retention_days = NULL` → **tidak** dipadam (forever).

## Bila purge berjalan

1. Cron: `cron/purge_history.php?key=CRON_SECRET` (contoh Hostinger daily)
2. Opportunistic: semasa login staf (`includes/auth.php`) untuk shop itu sahaja

## Skema seed

Dari `database/schema.sql`, pakej `basic` (landing: **Mula**) seed dengan `retention_days = 30`. Semak jadual `packages` di DB live — itu sumber kebenaran, bukan copy marketing.

## Ops

- Order belum bayar / masih aktif **tidak** dipurge oleh fungsi ini.
- Selepas naik taraf pakej, retention baru guna terus; history lama yang sudah terpadam tidak kembali.
