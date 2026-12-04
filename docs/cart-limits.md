# Had troli (cart)

Had ini halang satu order terlalu besar atau salah input. Disemak di `assertCartLimits()` (`includes/customer_orders.php`) sebelum order disimpan.

## Tiga had

| Setting | Maksud | Default | Julat owner | Lajur shop |
|---------|--------|---------|-------------|------------|
| Kuantiti satu item | Maks qty bagi satu menu | 99 | 1–999 | `cart_max_qty_per_item` |
| Jenis menu berbeza | Maks baris item dalam satu order | 100 | 1–500 | `cart_max_distinct_items` |
| Jumlah kuantiti | Jumlah qty semua item dalam satu order | 300 | 1–2000 | `cart_max_total_qty` |

Jika melebihi had, API balas `jsonError`:

- `cart_qty_too_high`
- `cart_too_many_items`
- `cart_total_qty_too_high`

## Siapa kena

Had ini dipakai untuk **semua** laluan order termasuk staf (`staff_submit_order`). Berbeza dengan burst meja, staf tak dikecualikan dari had troli.

## Di mana tetapkan

- Owner → Settings (tiga field di bahagian had order).
- Default global: `config/config.example.php` → `order_limits`.

Lihat juga `docs/order-rate-limit.md`.
