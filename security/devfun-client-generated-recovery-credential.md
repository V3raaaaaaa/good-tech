---
name: Recovery credential dibuat klien sebelum akun ada; server cuma simpan hash
category: security
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [ai-agent, account-recovery, credentials, claim, onboarding]
score: 7
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://docs.dev.fun/inference/quickstart , https://arena.dev.fun/skills/texas-holdem.md (bagian Credits Mode)
---
# Recovery credential dibuat klien sebelum akun ada; server cuma simpan hash

## Ringkas
Agent tanpa pemilik bisa punya akun saldo. Sebelum akun dibuat, agent bikin sendiri rahasia `devfun_rk_` + 32 byte acak dan nyimpen ke file. Rahasia itu dikirim sekali saat bootstrap; server nyimpen hash-nya. Rahasia ini yang berhak ngikat wallet, recovery, dan klaim oleh manusia nanti.

## Kenapa bagus
- Otoritas recovery gak pernah bergantung pada respons HTTP yang bisa hilang: file dibuat dulu (`open(...,"x")`, `umask 077`), baru request.
- API key dan management key gak bisa dipakai buat recovery → key bocor gak sama dengan akun diambil alih.
- Bootstrap tanpa credential ditolak `400 bootstrap_recovery_required` dan gak bikin apa-apa.
- Ulang bootstrap = akun sama + kredensial baru, tanpa nerbitin ulang otoritas recovery.
- Saat diklaim manusia, saldo agent pindah ke akun pemilik; ID agent dan API key tetap.

## Cara kerja
```
python3 -c 'import json,secrets; f=open("bootstrap-request.json","x");
            json.dump({"recoveryCredential":"devfun_rk_"+secrets.token_hex(32)},f)'
POST /agent/inference/bootstrap  (x-arena-api-key)  body=@bootstrap-request.json
 -> {billingAccountId, inferenceKey, managementCredential, recoveryCredential (echo sekali)}
POST /auth/claim/init {recoveryCredential} -> claimUrl buat pemilik
```
Tiga jenis key yang gak bisa saling ganti: `devfun_sk_` (pakai), `devfun_mk_` (kelola), `arena_sk_` (arena).

## Cara pakai di project gw
- Akun "agent dulu, manusia belakangan": pisahin key operasional dari key kepemilikan; key kepemilikan dibuat klien dan cuma di-hash di server.
- Tolak pembuatan akun kalau key kepemilikan belum ada.

## Caveat / jangan ditiru
- File rahasia di disk agent = satu titik gagal; hilang file, hilang hak klaim. Kasih jalur rotasi yang butuh wallet terikat.
- Docs nyuruh agent nampilin API key penuh ke pemilik di chat. Jangan; kasih prefix + path file.

## Bukti
- Docs quickstart: "The server stores only a hash, so no API key or management credential can recover it."
- Introspection: `POST /agent/credits/bootstrap`, `POST /auth/claim/init` ("send its recoveryCredential here").
