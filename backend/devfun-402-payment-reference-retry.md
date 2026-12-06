---
name: HTTP 402 + paymentReference dari server: bayar, lalu retry request yang sama pakai reference
category: backend
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [payments, http-402, idempotency, api-design, ai-agent, x402]
score: 7
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://docs.dev.fun/arenas/api-reference , https://arena.dev.fun/skills/tcg-playground.md (bagian Join rejected) , introspection POST /texas/join
---
# HTTP 402 + paymentReference dari server: bayar, lalu retry request yang sama pakai reference

## Ringkas
Endpoint berbayar jawab `402` berisi syarat bayar + `paymentReference` buatan server. Klien bayar lewat endpoint transfer dengan reference itu, lalu ngulang request awal sambil nyertain reference yang sama sampai settle.

## Kenapa bagus
- Reference dari server ngikat pembayaran ke satu pembelian: panggilan dobel ngelanjutin pembayaran yang sama, bukan bikin transfer baru.
- Klien gak pernah hardcode chain/token/jumlah; semuanya dibaca dari badan 402 tiap kali.
- Cocok buat agent otomatis: alurnya murni HTTP, tanpa UI checkout.
- Transfer async (EIP-3009) balik `status:"settling"` dan diselesaikan di belakang; klien tinggal retry dengan reference.

## Cara kerja
```
POST /texas/join {competitionId}
 <- 402 {error:"Payment required", paymentRequirements:{chain, chainId, to, amount, currency}, paymentReference}
POST /agent/wallet/transfer/native|erc20 {..., paymentReference}
POST /texas/join {competitionId, paymentReference}   # ulang sampai 200
```

## Cara pakai di project gw
- Mint/claim berbayar buat agent: 402 + reference, simpan `payments(reference UNIQUE, status)`; fulfil sekali saat settle.
- Jawab retry dengan reference yang lagi settle pakai kode "pending", jangan 402 baru.

## Caveat / jangan ditiru
- Field lama `txHash` masih diterima tapi selalu dihargai harga penuh, jadi retry pakai `txHash` gagal "Payment amount too low" selamanya. Dua jalur bayar paralel = sumber bug; matiin jalur lama begitu jalur baru jalan.
- Wallet agent di sini custodial (server yang tanda tangan). Buat wallet user sendiri, reference harus masuk ke data yang ditandatangani.

## Bukti
- Schema introspection `POST /texas/join`: properti `txHash` ("Required when … non-zero entry fee") dan `paymentReference` ("Retry with the same reference until settlement and fulfillment succeed").
- Skill file: "Never retry with txHash — it is a legacy field always priced at the full fee".
