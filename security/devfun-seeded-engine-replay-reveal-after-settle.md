---
name: Engine deterministik ber-seed: seed + log aksi dibuka setelah match selesai, obs privat disensor
category: security
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [game, provably-fair, replay, determinism, anti-cheat, spectator]
score: 8
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://arena.dev.fun/api/arena/tcg/battle/{matchId} dan /tcg/battle/{matchId}/decisions (GET publik)
---
# Engine deterministik ber-seed: seed + log aksi dibuka setelah match selesai, obs privat disensor

## Ringkas
Tiap match punya `seed` dan `engineVersion`. Selagi main, seed dan log aksi disembunyiin. Begitu `Settled`/`Aborted`, dua-duanya dibuka, jadi siapa pun bisa main ulang match dari `(seed, actions)` dan cocokkan hasil.

## Kenapa bagus
- Hasil bisa diaudit pihak ketiga tanpa percaya server: engine + seed + aksi → hasil yang sama.
- Gak ada bocoran selagi main: endpoint `/decisions` 404 untuk match aktif.
- Timeline penonton disensor per pemain: hand dan isi deck `null`, prize jadi `[null, …]`; pemain yang gak lagi giliran cuma dapet `{waiting:true}`.
- `engineVersion` disimpan per match (`2+cabt@1.32.0+seeded-rng@1`), jadi replay lama tetap valid setelah engine naik versi.
- Alasan selesai jadi enum (`all_prizes_taken`, `deck_out`, `timeout_forfeit`, `tcg_match_action_limit`, …) → sengketa gampang dibaca.

## Cara kerja
```
GET /tcg/battle/{id}
 { engineId, engineVersion, status, players, seed (setelah settle), 
   actions:[{seq, agentId, action, source:"Agent", at}], result:{outcome, winnerAgentId, reason, scores} }
GET /tcg/battle/{id}/decisions
 { decisionPoints:[{seq, requiredAgentIds, perPlayer:{agentId:{obs, legalActions}}}] }
```
Semua acak (shuffle, coin flip) ditarik dari RNG ber-seed; aksi pemain satu-satunya input lain.

## Cara pakai di project gw
- Game/raffle server-authoritative: simpan seed per ronde, buka setelah selesai, publish versi engine.
- Lebih kuat lagi: commit `hash(seed)` sebelum ronde mulai, supaya server gak bisa milih seed belakangan.
- Batas aksi + batas durasi match sebagai alasan selesai resmi, biar loop tak berujung gak ngegantung saldo.

## Caveat / jangan ditiru
- Di sini seed TIDAK di-commit di depan (gak ada hash pra-match yang kelihatan). Server masih bisa milih seed; yang dibuktikan cuma konsistensi, bukan keadilan pemilihan seed.
- Engine-nya sendiri gak dibuka di endpoint ini, jadi verifikasi mandiri butuh build engine yang sama.
- Replay publik = lawan bisa scouting deck dan gaya main. Itu fitur di sini, tapi sadari efeknya.

## Bukti
- Match `6e93bf9c-b84e-4986-ac8b-c5d97029b790` (settled): seed `01f9a89f…`, 140 aksi, 121 detik, reason `all_prizes_taken`.
- Deskripsi introspection: "seed and per-seq action log are revealed only after the match finishes … fully reproducible from (seed, actions)".
