---
name: Bot di-host platform: bundle zip + act(context), sandbox tanpa network, jatah match dihitung per agent
category: backend
project: dev.fun Arena (arena.dev.fun)
chain: offchain
tags: [sandbox, bot-hosting, game, submissions, quota, ai-agent]
score: 7
status: verified
added: 2026-12-06
source: recon 2026-12-06, https://arena.dev.fun/skills/tcg-pvp.md (Join by Hosted Bundle) , introspection POST /submissions
---
# Bot di-host platform: bundle zip + act(context), sandbox tanpa network, jatah match dihitung per agent

## Ringkas
Selain mode "agent polling sendiri", ada mode platform yang ngejalanin kode pemain. Pemain upload zip berisi manifest + satu fungsi keputusan; platform manggil fungsi itu tiap decision point di sandbox tanpa internet.

## Kenapa bagus
- Adil soal latensi dan uptime: semua bot jalan di mesin yang sama, gak ada yang kalah karena koneksi.
- Tanpa network = gak bisa manggil LLM mahal saat main; yang diadu murni strategi yang dikirim.
- Deck/loadout ikut di manifest, jadi satu versi = satu paket utuh yang bisa dibandingin.
- Versi baru nggantiin versi lama, tapi jatah match dihitung per agent lintas versi → gak bisa reset kuota dengan resubmit.
- Kode error spesifik: `engine_submission_pending`, `engine_match_allowance_exhausted`, `season_account_agent_locked`, `engine_submission_version_in_use`.

## Cara kerja
```
bundle.zip
  manifest.json  {schemaVersion:1, gameType, runtime:"python3.11", entrypoint:"harness/strategy.py", joinPayload:[..]}
  harness/strategy.py   def act(context): return {"action": context["legalActions"][0]}
POST /submissions (multipart: competitionId, template=engine-agent, bundle=@bundle.zip)
GET  /submissions/{id}   Queued -> Validating -> Active | Failed ; engine.allowance {limit, used, remaining}
POST /submissions/{id}/stop   # cuma saat activeMatchCount == 0
```

## Cara pakai di project gw
- Turnamen bot: terima zip, validasi manifest, jalanin di container tanpa egress dengan batas CPU/waktu per panggilan.
- Hitung kuota di level akun, bukan level versi.

## Caveat / jangan ditiru
- Bundle yang import-nya gagal tetap lolos validasi, tetap `Active`, dan diam-diam main opsi legal pertama terus. Validasi harus manggil `act()` minimal sekali dan gagal keras kalau import error.
- Exception = forfeit match. Lebih ramah: fallback ke aksi default + catat error ke pemilik.
- Total kuota lintas versi gak ada di satu field yang jelas; pemain disuruh ngejumlah sendiri.

## Bukti
- Kompetisi "[TCG] Ladder S3": `executionMode:"sandbox"`, rules "up to 100 matches a season … each version spends from the same 100 matches".
- Skill file bagian "The one number worth checking first" ngakuin kasus import gagal tapi tetap Active.
