# Stesen dapur / minuman

Stesen = skrin tiket (tablet dapur). Berbeza dari **kategori menu** pelanggan — lihat `docs/menu-categories.md`.

## Stesen sistem

Setiap shop auto-dapat dua stesen (`ensureShopStations()` dalam `includes/stations.php`):

| kod | Default nama |
|-----|----------------|
| `dapur` | Dapur / Kitchen |
| `minuman` | Minuman / Drinks |

## Stesen custom (Pro)

- Feature gate: `shopHasFeature($shop, 'custom_stations')` → pakej `pro` sahaja (`includes/shop.php`).
- Owner UI: `admin/owner/stations.php`
- Had: `maxCustomStations()` = **8** stesen custom (`is_system = 0`).
- Kod dijana dari nama (`stationKodFromName`); tidak boleh guna `dapur` / `minuman`.

## Routing tiket

- Menu item boleh ada `station_id`. Jika kosong, fallback ikut `kategori` (`minuman` → stesen minuman, lain → dapur).
- Semasa order dibuat, `station_id_saat_order` disimpan pada `order_items` (snapshot), supaya tukar menu kemudian tidak alihkan tiket lama.
- Skrin: `admin/dapur.php` / `admin/minuman.php` (+ `?station=` untuk custom).

## Akses staf

`userCanAccessStation()`:

- **Owner** — semua stesen
- **Kasir** — boleh kemaskini status item mana-mana stesen melalui hub (`item_status.php`)
- **Dapur / minuman** — jika `users.station_id` diisi, terkunci ke stesen itu; jika kosong, ikut role vs kod `dapur` / `minuman`

## Pakej

Kod DB pakej ialah `basic` / `standard` / `pro`. Landing papar `basic` sebagai **Mula**. Stesen custom hanya Pro.
