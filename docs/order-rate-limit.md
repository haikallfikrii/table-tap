# Had order (anti double-tap)

Ada dua lapisan had untuk order pelanggan. Staf key-in tidak kena kedua-duanya.

## 1. Burst per meja

Fungsi: `assertTableOrderRateLimit()` atau `assertSessionOrderRateLimit()` (cafe mode) dalam `includes/customer_orders.php` dan `includes/cafe_sessions.php`.

Kiraan: bilangan order **belum bayar** (`status_bayar = belum_bayar`), tidak dibatalkan, dalam tingkap `table_burst_seconds` terakhir, untuk meja yang sama.

Jika jumlah ≥ `table_burst_max_orders` → HTTP 429, mesej `order_rate_limited`.

| Setting | Default | Julat (owner) | Lajur shop |
|---------|---------|---------------|------------|
| Tingkap (saat) | 90 | 10–600 | `order_burst_seconds` |
| Maks order belum bayar | 30 | 1–200 | `order_burst_max` |

Owner ubah di **Settings** (`admin/owner/settings.php`). Default global dalam `config/config.example.php` → `order_limits`.

Bila order dah dibayar atau dibatalkan, kiraan turun dan meja boleh order lagi.

## 2. Delivery: sama email

`assertDeliveryContactRateLimit()` hanya untuk `jenis_hidang = delivery`.

Jika email sama dah ada ≥ 2 order delivery dalam 8 saat terakhir → 429. Email lain tak terjejas.

## Tak kena had

- Meja virtual "Delivery" (`jenis_hidang = delivery` dalam burst meja) dikecualikan dari burst meja.
- Staf key-in (`sumber_order = staf`) di `includes/helpers.php`.

## Kalau pelanggan kena 429 tiba-tiba

1. Semak sama ada ada order belum bayar lama di meja itu (kasir patut tandakan lunas).
2. Naikkan `order_burst_max` atau tingkap masa untuk meja besar (contoh 50 untuk 30+ meja).
3. Jangan turunkan had di bawah default tanpa tahu sebabnya.

Lihat juga `docs/cart-limits.md` dan `docs/troubleshooting-order-fail.md`.
