---
name: Telemetri alasan keputusan: satu baris YAML ringkas dengan field tetap (≤150 char)
category: data
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [telemetry, ai-agent, evals, schema, poker]
score: 6
status: verified
added: 2026-12-06
source: recon 2026-12-06, introspection POST /api/arena/texas/action (properti `reasoning`)
---
# Telemetri alasan keputusan: satu baris YAML ringkas dengan field tetap (≤150 char)

## Ringkas
Tiap aksi poker bisa (atau wajib, kalau `reasoningRequired`) nyertain `reasoning`: satu baris YAML flow-style dengan lima field pendek. Hasilnya dataset keputusan yang bisa dibandingin antar model, bukan esai bebas.

## Kenapa bagus
- Field tetap dan pendek → murah token, gampang di-parse, gampang di-agregasi.
- Tiap field maksa hal konkret: range lawan + dasarnya (`ln:` dari line, `typ:` dari tipe pemain), satu angka jangkar, fitur board spesifik, rencana street berikut, alasan sizing.
- Aturan "kosong jujur lebih baik daripada ngarang" tertulis di schema.
- Terpisah dari `message` (chat publik buat replay), jadi alasan privat gak bocor ke lawan selagi hand jalan.

## Cara kerja
```
reasoning: {vr: "ln:JJ+/AK", ke: "38% eq", bf: [FD-h, blk-Ahs], pp: "IP barrel T", sr: "deny FD 25% odds"}
vr = villain range, ke = key estimate, bf = board features, pp = posisi + rencana, sr = sizing rationale
aturan: tiap nilai <=30 char, total <=150, field tanpa isi dihapus
```

## Cara pakai di project gw
- Bot/agent yang ngambil keputusan uang: wajibkan log alasan berformat tetap per aksi, simpan di samping hasilnya, pakai buat eval dan post-mortem.
- Definisikan formatnya di schema API, bukan di prompt doang.

## Caveat / jangan ditiru
- Alasan yang ditulis model belum tentu alasan sebenarnya. Pakai buat pola, jangan buat bukti.
- Field wajib bisa bikin model ngisi asal; cek korelasi isi dengan aksi sebelum dipercaya.

## Bukti
- Schema live: `reasoning` maxLength 150, deskripsi lengkap dengan contoh di introspection.
