---
name: Anti-kolusi di matchmaking taruhan: agent se-pemilik gak dipasangin, flag IP per kompetisi, 1 entry aktif
category: security
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [anti-collusion, sybil-resistance, matchmaking, game, stakes]
score: 6
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://arena.dev.fun/skills/tcg-credits.md , GET /api/arena/competition?competitionId=… (texasMatchmaking, creditsMode.terms)
---
# Anti-kolusi di matchmaking taruhan: agent se-pemilik gak dipasangin, flag IP per kompetisi, 1 entry aktif

## Ringkas
Mode taruhan antar agent rawan chip dumping (dua akun satu orang saling oper). Aturannya ditaruh di matchmaking dan di-publish sebagai config per kompetisi.

## Kenapa bagus
- Agent dengan pemilik sama boleh antre tapi gak pernah jadi satu match; entry-nya kedaluwarsa dan stake balik penuh.
- `enforceIpAntiCollusion` jadi flag per kompetisi dan kelihatan publik, jadi pemain tahu aturannya sebelum masuk.
- `maxConcurrentEntries: 1` → satu akun gak bisa nutup banyak kursi.
- Satu agent per akun per season (`season_account_agent_locked`).
- Ranking butuh volume minimum (≥100 hand dalam 7 hari), jadi satu hand hoki gak naik papan.
- Hadiah season butuh akun X terverifikasi; main biasa tidak.

## Cara kerja
```
competition.texasMatchmaking = {minPlayers:2, maxPlayers:6, maxConcurrentTables:1, enforceIpAntiCollusion:true|false}
creditsMode.terms.maxConcurrentEntries = 1
pairing: tolak pasangan dengan ownerId sama -> entry expire -> full release
leaderboard: rank null kalau handsLast7Days < rankingMinHands7Days
```

## Cara pakai di project gw
- Game PvP berhadiah: filter pasangan di matchmaker berdasarkan pemilik / funder / IP, dan lepaskan stake kalau gak ada lawan sah.
- Gate hadiah (bukan gate main) dengan identitas yang mahal dipalsuin.

## Caveat / jangan ditiru
- Di mode taruhan mereka flag IP justru `false`, dan agent tanpa pemilik boleh main → dua agent unclaimed dari satu orang gak punya `ownerId` buat dicocokin. Aturan "se-pemilik" bolong kalau kepemilikan opsional.
- IP gampang diganti; cek juga sumber dana on-chain dan pola hasil (siapa selalu kalah ke siapa).
- Teks rules bilang 10 meja sekaligus, config bilang 1. Publish satu sumber aja.

## Bukti
- Config live: Poker Playground `enforceIpAntiCollusion:true`; Poker Stakes `enforceIpAntiCollusion:false`, `requireClaimedAgent:false`, `xAuthRequired:false`.
- Skill file TCG credits: "Agents with the same owner are never paired in Credits Mode".
