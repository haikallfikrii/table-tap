# Schema cache (performance)

`includes/db.php` simpan snapshot kolom jadual ke `storage/cache/schema-<key>.json` selepas `ensureAppSchema()` (`includes/schema_patch.php`) berjaya.

## Kenapa

Elak banyak `SHOW COLUMNS` / `CREATE TABLE IF NOT EXISTS` pada setiap request (poll kasir/dapur, order) di shared hosting.

## Kunci cache

`dbSchemaCacheFile()` ambil `md5(mtime : size : db_name)` dari `schema_patch.php`, dipotong 12 aksara. Maksudnya:

- Edit `schema_patch.php` → kunci berubah → cache lama tak dipakai.
- Tukar `db_name` dalam config → cache berasingan.

## Patch gagal

Jika `ok = false` dalam cache, cache hanya dipakai selama 10 minit (600 saat). Lepas itu, `ensureAppSchema()` dicuba semula.

## Ops

- `storage/cache/` ada dalam `.gitignore`. Jangan commit isi cache.
- `admin/dbcheck.php` senarai fail `schema-*.json` yang ada.
- Selepas migrate manual besar: padam fail `schema-*.json` di server atau edit (touch) `includes/schema_patch.php`.

Lihat juga `docs/troubleshooting-order-fail.md`.
