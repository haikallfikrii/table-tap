# Aliran status item

Setiap baris dalam `order_items` ada `status_item`. API: `admin/api/item_status.php` — POST `{ item_id, status }`.

Alias: `selesai` diterima dan dipetakan ke `siap`.

## Status dapur / stesen

| Status | Maksud | Siapa boleh set |
|--------|--------|-----------------|
| `menunggu` | Baru / belum mula | dapur, minuman, kasir, owner |
| `sedang_dimasak` | Sedang sediakan | sama |
| `siap` | Siap ambil / hantar | sama |

Staf dapur/minuman hanya boleh ubah item stesen mereka (kecuali kasir/owner).

## Status waiter / ambil

| Status | Maksud | Siapa |
|--------|--------|--------|
| `diambil` | Waiter ambil dari dapur | waiter, kasir, owner |
| `dihantar` | Sampai ke pelanggan (atau diambil pelanggan) | waiter, kasir, owner |

Mod **self-pickup**: `dihantar` juga boleh diset oleh dapur/minuman/kasir/owner, dan auto-mute `pickup_alert`.

## Kesan pada `orders.status_order`

- Bila item jadi `sedang_dimasak`, `siap`, atau `diambil` — jika order masih `menunggu`, naik ke `diproses`.
- Bila **semua** item dalam order sudah `dihantar` — order jadi `selesai`.

Order dibatalkan (`dibatalkan`) tidak boleh dikemaskini (query filter).

Lihat juga `docs/self-pickup.md`, `docs/kitchen-stations.md`.
