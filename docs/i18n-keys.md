# i18n keys

Fail: `includes/lang/my.php` dan `includes/lang/en.php`. Setiap key **mesti ada dalam kedua-dua fail**.

## Amalan

1. Tambah key di kedua-dua bahasa dalam susunan yang sama.
2. Halaman PHP hantar subset ke JS melalui atribut `data-i18n` (JSON). Contoh: `admin/kasir.php`, `admin/waiter.php`, `public/confirmation.php`.
3. Elak hardcode string BM/EN dalam JS. Ambil dari `data-i18n`.
4. Asset JS/CSS guna `?v=filemtime` (`includes/helpers.php`), jadi selepas deploy browser tablet dapat fail baru bila reload. Kalau masih nampak teks lama, reload penuh.

## Kumpulan key yang kerap

| Prefix / key | Kegunaan |
|--------------|----------|
| `order_failed`, `order_rate_limited`, `order_network_error` | Mesej gagal hantar order |
| `shop_closed_hours` | Kedai tutup ikut jam |
| `mark_paid`, `mark_paid_manual` | Tandakan lunas |
| `cash_*` | Modal bayar tunai dan baki |
| `cod_*` | COD / tunai dipegang waiter |
| `proof_*` | Upload bukti DuitNow |
| `printer_*`, `autoprint_*` | Printer Bluetooth dan auto-print |
| `order_burst_*`, `cart_*` | Had order di Owner → Settings |
| `lp_*` | Landing page |
