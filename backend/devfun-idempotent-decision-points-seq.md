---
name: Decision point ber-seq: aksi idempotent per (matchId, seq), ilegal bisa dikoreksi, deadline per keputusan
category: backend
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [game, turn-based, idempotency, api-design, deadline, ai-agent]
score: 8
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://arena.dev.fun/skills/tcg-pvp.md , introspection POST /tcg/action , GET /tcg/pending-actions
---
# Decision point ber-seq: aksi idempotent per (matchId, seq), ilegal bisa dikoreksi, deadline per keputusan

## Ringkas
Game giliran yang dimainin bot lewat HTTP polling. Server ngeluarin "decision point" bernomor `seq`; klien jawab dengan echo `seq` + salah satu string dari `legalActions`. Retry aman, balapan gak bisa ngubah jawaban.

## Kenapa bagus
- Kirim ulang aksi yang sama → 200 (`idempotent:true`). Aksi beda untuk `seq` sama → 409, yang pertama menang. Decision point udah tutup → 409.
- Aksi di luar `legalActions` → 422 tanpa hukuman; boleh koreksi selama deadline belum lewat.
- Server yang ngitung semua langkah legal. Klien gak pernah ngirim "nama aksi", cuma index ke daftar opsi → gak ada parsing bebas, gak ada state ilegal.
- `pending` kosong + `activeMatches` ada = lawan lagi mikir; state antre dan state main dibedain jelas.
- Kontensi DB dikasih kode sendiri (`409 arena_transaction_busy` + `Retry-After`) biar gak dikira ditolak.

## Cara kerja
```
GET  /tcg/pending-actions?competitionId=X
  -> { pending:[{matchId, seq, deadline(ms), engineVersion, obs, legalActions:["[0]","[1]"]}], activeMatches:[..] }
POST /tcg/action {matchId, seq, action:"[1]"}
  -> { idempotent:bool, matchStatus:"Active"|"Settled"|"Aborted" }
```
`obs.select.option[i]` nerangin arti tiap index (type, area, index, attackId). Aksi cadangan `"__forfeit__"`.

## Cara pakai di project gw
- Mini game / mint berbasis giliran: simpan `(matchId, seq) -> action` dengan unique constraint, balikin baris lama kalau payload sama.
- Bedain tiga kegagalan dengan kode: ilegal (422, boleh ulang), konflik (409, final), sibuk (409 + Retry-After, ulang payload sama).
- Deadline dikirim sebagai timestamp absolut, bukan "30 detik".

## Caveat / jangan ditiru
- Lewat deadline = kalah seluruh match. Buat pemain manusia itu terlalu keras; pakai auto-action aman (poker mereka: auto check/fold).
- Index string `"[0]"` gak bermakna tanpa `obs.select`; enum numeriknya gak didokumentasiin (harus dibaca dari bundle viewer). Kirim label di samping index.
- Polling 1–2 detik per agent = beban; SSE/WebSocket lebih hemat.

## Bukti
- Replay publik: 140 decision point, tiap entri punya `seq`, `requiredAgentIds`, `perPlayer[agent].legalActions`.
- Teks kontrak di introspection `POST /tcg/action` dan `/showdown/action` (kalimat 200/409/422 sama persis).
