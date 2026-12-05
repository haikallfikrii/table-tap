# Batalkan pesanan (owner sahaja)

Hanya **owner** boleh batalkan order. Kasir/waiter/dapur tidak ada butang ini.

## Laluan

- API: `admin/api/cancel_order.php` — `requireLoginApi(['owner'])`
- UI: butang pada kad order di kasir hanya jika `data-can-cancel="1"` (ditetapkan di `admin/kasir.php` bila role = owner)
- JS: `cancelOrder()` dalam `assets/js/kasir.js` → confirm dialog → POST `{ order_id }`

## Apa yang berlaku

1. `cancelShopOrder()` (`includes/shop.php`) set `status_order = dibatalkan` dan `pickup_alert = 0`.
2. Order hilang dari senarai aktif kasir/dapur (poll filter keluar `dibatalkan`).
3. Order tidak masuk pendapatan; masih kelihatan dalam sejarah selagi belum dipurge.
4. Alert owner dicipta (`jenis = order_cancelled`) dengan nama staf, meja, dan jumlah — kecuali order sudah dibatalkan sebelum ini.

## Nota ops

- Batalkan = void. Tiada reverse pembayaran automatik (TableTap tidak charge kad).
- Kalau order sudah `lunas`, batalkan masih dibenarkan oleh API; pastikan duit dikembalikan manual jika perlu.
- Staf biasa yang silap order: owner login di tablet kasir, atau owner buka dashboard sendiri.
