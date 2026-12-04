# Staff order (key-in)

Staf (waiter / kasir / owner) boleh hantar order untuk meja tanpa pelanggan scan QR.

## Laluan

- Halaman: `admin/staff_order.php` (`?from=kasir|waiter|owner&table_id=…`)
- Submit: `admin/api/staff_submit_order.php`
- Butang "Order staf" dalam dashboard kasir buka popup (`data-staff-order-popup`).
- Order disimpan dengan `sumber_order = 'staf'`.

## Guna untuk

- Grab / Foodpanda / order telefon yang perlu dimasukkan manual
- Pelanggan tak mahu scan QR
- Meja tanpa telefon

## Peraturan yang berbeza dari pelanggan

| Perkara | Pelanggan (`qr`) | Staf (`staf`) |
|---------|------------------|---------------|
| Had burst per meja | Ya (`table_burst_*`) | **Tidak** (`includes/helpers.php`) |
| Semakan jam buka | Ya (`assertShopAcceptingOrders`) | **Tidak**, hanya semak shop `aktif` |
| Had kuantiti cart | Ya | Ya |

Maksudnya: staf boleh hantar order walaupun di luar jam buka, dan walaupun meja baru hantar order dalam tingkap burst. Ini disengajakan supaya order telefon tak tersekat.

## Selepas submit

- API balas JSON `ok: true` dengan `order_id` dan jumlah.
- Halaman staf redirect ke `?ordered=<id>&meja=<no>` dan papar mesej `staff_order_ok`.

## Kalau submit gagal

- Server cuba sambung semula DB sekali sahaja untuk ralat transient (lost connection, deadlock). Ini retry sisi server, bukan retry dari browser.
- Ralat tetap akan dilog ke `orderFailLog` dengan `src = createShopOrder`. Semak `admin/dbcheck.php`.
- Lihat juga `docs/troubleshooting-order-fail.md`.
