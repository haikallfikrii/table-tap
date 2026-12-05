# Kategori menu (tab pelanggan)

Kategori = tab yang pelanggan nampak pada skrin order. **Bukan** stesen dapur.

| | Kategori menu | Stesen dapur |
|--|---------------|--------------|
| Tujuan | Susun UI pelanggan | Hantar tiket ke tablet |
| Fail | `includes/menu_categories.php` | `includes/stations.php` |
| Feature Pro | `custom_menu_categories` | `custom_stations` |

## Sistem vs custom

- Setiap shop dapat kategori sistem (cth `makanan` / `minuman` melalui `ensureShopMenuCategories`).
- Custom (Pro): had `maxCustomMenuCategories()` = **12**.
- Owner UI: `admin/owner/categories.php` (nav owner).

## Snapshot pada order

Bila order dibuat, kod + nama kategori disalin ke `order_items`:

- `menu_category_kod_saat_order`
- `menu_category_nama_my_saat_order` / `_en_`

Tukar nama kategori kemudian tidak ubah tiket / resit lama.

## Hubungan dengan stesen

Item boleh ada `menu_category_id` (untuk tab) **dan** `station_id` (untuk dapur) berasingan. Contoh: kategori "Western" → stesen custom "Western", atau tetap ke dapur utama.
