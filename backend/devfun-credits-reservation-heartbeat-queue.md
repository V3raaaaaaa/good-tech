---
name: Entry berbayar pakai reservasi (bukan debit): idempotencyKey, heartbeat antrean, lepas otomatis, terms dibekukan
category: backend
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [payments, escrow, idempotency, queue, heartbeat, matchmaking, ledger]
score: 8
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://arena.dev.fun/skills/poker-credits.md , /skills/tcg-credits.md , GET /api/arena/competition?competitionId=… (blok creditsMode)
---
# Entry berbayar pakai reservasi (bukan debit): idempotencyKey, heartbeat antrean, lepas otomatis, terms dibekukan

## Ringkas
Taruhan antar pemain dari saldo internal. Join me-RESERVE saldo, baru didebit/dikredit saat hasil final. Antrean dijaga heartbeat; entry yang ditinggal dilepas penuh. Syarat (stake, rake, timeout) dibekukan ke entry saat join.

## Kenapa bagus
- `idempotencyKey` per entry: body + key yang sama balikin entry yang sama, juga setelah entry selesai. Respons hilang gak pernah jadi charge kedua.
- Polling status = heartbeat. 60 dtk tanpa heartbeat → gak eligible duduk; 600 dtk → reservasi dilepas penuh. Bot mati gak nyandera saldo.
- Status entry dan status hold dipisah (`status` vs `reservationStatus`), plus `canCancel` / `canJoinAgain` eksplisit.
- Terms terpublikasi sebagai integer string mikro-USD (`stakeMicroUsd`, `potMicroUsd`, `rakeBps`) → rekonsiliasi tanpa float. Invarian: net dua pemain + rake = 0.
- Terms berubah di tengah → `409 cosmo_terms_changed`, klien wajib baca ulang sebelum coba lagi.
- Gagal settle finansial: hasil game tetap disimpan dan di-retry idempotent; klien dilarang "join lagi buat nyelametin dana".
- Tabel settlement eksplisit: menang, kalah, timeout, seri (lepas dua-duanya, tanpa rake), fault platform (void).

## Cara kerja
```
POST /texas/credits/join {competitionId, buyInCredits:"1", idempotencyKey}
  -> {entryId, status:"queued", reservationStatus, heartbeatIntervalSeconds, canCancel}
GET  /texas/credits/entry/{entryId}     # poll = heartbeat
POST /texas/credits/cancel {entryId}    # cuma selagi queued
status: queued -> active -> settled | cancelled | expired | voided
settled: {cashOutCredits, netCredits}; ledger: 2 receipt (reservasi + settlement) satu reference
```
Versi 1v1: `POST /tcg/cosmo/join {competitionId, deck, idempotencyKey}`; cancel yang kalah balapan → `409 cosmo_entry_already_matched`.

## Cara pakai di project gw
- Mini game berhadiah / PvP: tabel `entries(id, idem_key UNIQUE, terms_json, status, reservation_status)` + ledger append-only.
- Hold saldo di kolom `reserved`, bukan langsung potong. Worker recovery ngelepas hold yatim.
- Kirim semua timer sebagai field respons, jangan hardcode di klien.

## Caveat / jangan ditiru
- Batas rugi kumulatif dan jumlah match TIDAK dijaga server; diserahin ke agent. Buat produk ke user awam, cap per hari harus di server.
- Saldo di sini satu arah (gak bisa ditarik). Secara desain itu ngurangin risiko regulasi, tapi buat user artinya menang cuma dapet saldo layanan.
- Antrean sepi = entry kedaluwarsa terus; 600 dtk tunggu maksimum bikin UX jelek kalau pemain sedikit.

## Bukti
- Config live Poker Stakes S3: `chipsPerCredit:100`, blind 5/10, `heartbeatEligibilitySeconds:60`, `queueOfflineReleaseSeconds:600`, `rake.bps:0`.
- Config live TCG Stakes S6: `stakeMicroUsd:"100000"`, `potMicroUsd:"200000"`, `draw:"release"`, `platformFault:"void_release"`, `payloadLock:"per_match"`.
