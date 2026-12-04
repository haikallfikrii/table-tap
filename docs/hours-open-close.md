# Jam buka / tutup kedai

Field shop: `hours_enabled`, `open_time`, `close_time`. Ditetapkan di **Owner → Shift** (`admin/owner/shift.php`, API `admin/api/shift_action.php`).

## Bila kedai dianggap tutup

`shopIsOpenForOrders()` (`includes/shift.php`) pulangkan `false` jika:

- `status` bukan `aktif`, atau
- `hours_enabled = 1` dan masa semasa di luar `open_time`–`close_time`.

Jika `hours_enabled = 0`, kedai sentiasa terima order selagi `status = aktif`.

Jika `open_time` sama dengan `close_time`, dianggap 24 jam (sentiasa buka).

## Overnight

Jika `close_time <= open_time` (cth 16:00–02:00), window merentas tengah malam.

## Siapa yang kena had jam

| Laluan | Semak jam? |
|--------|-----------|
| Pelanggan `public/api/submit_order.php` | Ya → 403 `shop_closed_hours` |
| Delivery `public/api/delivery_checkout.php` | Ya |
| Cafe `public/api/cafe_checkout.php` | Ya |
| Staf `admin/api/staff_submit_order.php` | **Tidak** |

## Laporan harian

`shopBusinessDayBounds()` (`includes/shift.php`) guna window yang sama untuk closing report. Kalau jam kedai overnight, "hari perniagaan" bermula pada `open_time` hari itu dan tamat pada `close_time` hari seterusnya. Kalau `hours_enabled = 0`, guna hari kalendar (`appDayBounds`).
