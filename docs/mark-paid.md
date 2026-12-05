# Tandai lunas (kasir)

API: `admin/api/mark_paid.php` — role `kasir` atau `owner`.  
POST JSON: `{ order_id, send_receipt?, email? }`

## Apa yang diubah

Jika order belum `lunas`:

- `status_bayar = lunas`
- `waktu_lunas = appNow()`
- Jika `status_order` masih `menunggu` → jadi `diproses` (dapur boleh mula)
- Jika lajur delivery wujud → `payment_proof_status = confirmed`

Jika sudah lunas, API tetap `ok: true` dengan `already: true` (idempotent).

## E-resit (opsyen)

- `email` tidak kosong → disimpan pada order (`saveOrderCustomerEmail`)
- `send_receipt: true` → cuba `sendOrderReceiptEmail()`; respons ada `email_sent` / `email_error`

## Print bridge

Selepas lunas, server:

1. `queueKitchenTicketsForPrintBridge` — lepaskan tiket dapur yang menunggu bayaran (jika ada)
2. `enqueueReceiptPrintJob` — queue resit Wi-Fi bridge

Bluetooth auto-print di tablet kasir berasingan (lihat `docs/printer-kasir.md`).

## Delivery / COD

Lunas delivery / sahkan bukti DuitNow / COD guna `admin/api/confirm_payment.php` (`confirm`, `reject`, `cod_received`, `cod_held`) — bukan `mark_paid`. Lihat `docs/delivery-cod-duitnow.md`.
