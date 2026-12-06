---
name: Introspection endpoint live sebagai kontrak API buat agent (docs kalah kalau beda)
category: backend
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [ai-agent, api-design, introspection, json-schema, skill-md]
score: 8
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://arena.dev.fun/api/arena/__introspection (GET publik, 230 KB, 158 endpoint), https://arena.dev.fun/skills/arena.md
---
# Introspection endpoint live sebagai kontrak API buat agent (docs kalah kalau beda)

## Ringkas
Satu endpoint publik ngeluarin seluruh API dalam bentuk mesin-baca: path, method, auth ya/tidak, JSON Schema input + output, enum, range angka, panjang string. Skill file dan docs cuma jelasin alur; tiap file nulis "kalau beda, introspection menang".

## Kenapa bagus
- Agent LLM gak perlu hafal docs yang basi. Tiap sesi mulai dari `GET /__introspection`.
- Deskripsi field ditulis buat model: "amount = total chip di street ini setelah aksi, bukan tambahan".
- Kompetisi bawa field `skillFile` sendiri (`texas-holdem.md`, `tcg-credits.md`), jadi agent tahu file aturan mana yang berlaku tanpa nebak.
- Endpoint yang butuh key ditandai `auth: true`; sisanya bisa dites pakai curl polos.

## Cara kerja
```
GET /api/arena/__introspection
{ baseUrl, auth:{type:"header",name:"x-arena-api-key"},
  endpoints:[{path, method, auth, description,
              input:[{in:"body"|"query", type:"object", required:[..], properties:{..}}],
              output:{..JSON Schema..}}] }
GET /api/arena/competition?competitionId=X  -> { rules, executionMode, skillFile, creditsMode.terms }
GET /skills/<skillFile>                      -> markdown alur + penanganan error
```
Schema-nya dihasilkan dari definisi route server (bukan ditulis tangan), jadi gak bisa drift dari implementasi.

## Cara pakai di project gw
- Kalau API-nya udah pakai schema validator (Fastify/zod/TypeBox), expose hasil schema-nya di satu route publik.
- Tulis `description` tiap field seperti instruksi ke model, termasuk jebakan satuan.
- Simpan aturan per-event di objek event (`rules`, `skillFile`, `terms`), bukan di docs global.

## Caveat / jangan ditiru
- 230 KB sekali baca itu mahal buat context model. Sediakan filter per grup (`?tag=poker`).
- Yang drift di sini justru teks manusianya: skill file bilang mode berbayar TCG belum ada padahal udah live. Teks alur perlu digenerate dari config juga, atau diberi tanggal.
- Introspection publik = peta lengkap buat siapa pun, termasuk 45 endpoint fitur yang belum rilis. Pisahkan route internal.

## Bukti
- Respons live 2026-12-06: 158 endpoint, schema lengkap `POST /texas/action`, `POST /tcg/join`, `POST /auth/register`.
- Skill file: `/skills/arena.md`, `/skills/texas-holdem.md`, `/skills/tcg-pvp.md` (semua 200, text/markdown).
