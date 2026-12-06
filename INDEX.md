# good-tech index

Digenerate oleh `python3 goodtech.py index`. Jangan edit manual.

Total: 116 entry

## contracts

| Skor | Tech | Project | Status | Tags |
|---|---|---|---|---|
| 9 | [Immutable UpgradeCap manager dengan timelock 48 jam per cap (Sui)](contracts/blastfun-sui-upgradecap-timelock-manager.md) | Blast (blast.fun) | verified | upgrade, timelock, governance, move, custody |
| 9 | [Launch coin + fee split permanen dalam satu Jito bundle](contracts/forkswiki-atomic-locked-fee-split-launch.md) | forks.wiki | verified | launchpad, pump-fun, fee-share, jito, bundle, github, non-custodial |
| 9 | [Kunci token ke satu pool V4 kanonik: otorisasi transient per arah + ban venue lewat codehash](contracts/quotrons-v4-hook-canonical-routing-lock.md) | QUOTRONS | verified | uniswap-v4, hook, fee-enforcement, transient-storage, venue-lock, erc404 |
| 8 | [Supply fixed di-mint sekali ke reserve, dirilis cuma lewat surrender NFT dengan receipt guard](contracts/balance-fixed-reserve-surrender-release.md) | BALANCE / Exchange (Jack Butcher) | verified | erc20, nft-to-token, fixed-supply, reentrancy, receipt |
| 8 | [On-chain keccak PoW mint (burst difficulty)](contracts/hashcats-onchain-keccak-pow-mint.md) | Hashcats (hashcats.fun) | verified | pow, mint, nft, difficulty, no-backend |
| 8 | [Admin yang bisa di-renounce on-chain, dengan batas keras sebelumnya (gak bisa blok pair/EOA/7702, pause cuma sebelum launch)](contracts/jagent-renounce-with-hard-limits.md) | $JAGENT (jager.live) | verified | admin-minimization, renounce, pause, pool-blocking, eip-7702, fair-mint |
| 8 | [Fee hook dipecah di dalam swap ke pot yang tujuannya dikunci (sealed sinks), tanpa fungsi sweep](contracts/quotrons-sealed-destination-locked-fee-pots.md) | QUOTRONS | verified | uniswap-v4, hook, fee-split, treasury, custody, keeper |
| 8 | [Claim vault voucher EIP-712 + cap harian per wallet & global on-chain](contracts/tinylegends-claim-vault-voucher-daily-caps.md) | Tiny Legends | verified | p2e, voucher, eip712, claim, rate-limit, hot-key, game-economy |
| 8 | [LP graduation full-range dikunci di locker tanpa fungsi remove](contracts/vibevibe-full-range-lp-locker-no-remove.md) | vibe/vibe (Seedify) | verified | uniswap-v4, lp-lock, graduation, anti-rug, immutable |
| 8 | [Transfer token dikunci sampai graduate + allowlist venue](contracts/vibevibe-transfer-lock-venue-allowlist.md) | vibe/vibe (Seedify) | verified | launchpad, bonding-curve, anti-sniper, anti-rug, erc20, uniswap-v4 |
| 8 | [Off-chain → on-chain item export pakai voucher EIP-712 dari KMS signer + daily cap on-chain](contracts/yieldfields-kms-signed-export-voucher-daily-cap.md) | Yield Fields | verified | eip712, voucher, aws-kms, erc1155, blast-radius, game-items |
| 8 | [Rebate Dutch auction + GTD merkle + trading lock](contracts/yieldfields-rebate-dutch-auction-gtd.md) | Yield Fields | verified | nft-mint, dutch-auction, merkle, erc721a, erc721c, refund |
| 7 | [Token "warna" CMYK yang ikut pindah proporsional tiap transfer (largest-remainder)](contracts/balance-proportional-ink-largest-remainder.md) | BALANCE / Exchange (Jack Butcher) | verified | erc20, provenance, art-token, rounding, transfer-hook |
| 7 | [Creator rights buat akun sosial lewat account commitment + attestation backend](contracts/blastfun-creator-claim-account-attestation.md) | Blast (blast.fun) | verified | creator-fees, attestation, ed25519, domain-separation, social-login |
| 7 | [Merkle allowlist dengan domain separation, index di leaf dan cap per wallet](contracts/blastfun-domain-separated-merkle-allowlist.md) | Blast (blast.fun) | verified | merkle, allowlist, presale, blake2b, second-preimage |
| 7 | [Mint di-gate identitas on-chain (registrar Agent ID) + quota sosial pakai tanda tangan EIP-712 server, 1 akun sosial = 1 ID](contracts/jagent-agent-id-gate-and-signed-social-quota.md) | $JAGENT (jager.live) | verified | sybil-resistance, identity, eip712, quota, social-tasks, referral |
| 7 | [Launch dengan finalisasi satu arah: fee launch 90% anti-sniper → 3% permanen, semua fungsi setup terkunci](contracts/quotrons-one-way-launch-finalization.md) | QUOTRONS | verified | launch, anti-snipe, finalization, setup-lock, admin-minimization |
| 7 | [PoW mint dengan domain-separated digest + maxPrice + 1 mint/block](contracts/unicred-pow-maxprice-anchor-window.md) | UNICRED (unicred.fun) | verified | pow, mint, nft, slippage, uniswap-v4 |
| 7 | [Tax token yang dikonfigurasi creator lewat hook Uniswap v4 (cash/reflection/burn/pair)](contracts/vibevibe-v4-hook-creator-tax-weights.md) | vibe/vibe (Seedify) | verified | uniswap-v4, hook, tax, reflection, buyback, tokenomics, launchpad |
| 7 | [Staking escrow dengan ETH backing per-NFT (bobot fertility) + unstake tetap jalan saat pause](contracts/yieldfields-staking-eth-backing-exit-while-paused.md) | Yield Fields | verified | nft-staking, backing, burn-to-redeem, pause, erc7201, uups |
| 6 | [Wallet-bound ERC-721 yang auto-mint pas address pertama kali nerima token](contracts/balance-auto-soulbound-wallet-artwork.md) | BALANCE / Exchange (Jack Butcher) | verified | erc721, soulbound, onchain-svg, erc20-hook, holder-art |
| 6 | [Migrasi saldo ke kontrak baru yang dikunci total snapshot immutable (import cuma bisa ditutup kalau angkanya pas)](contracts/jagent-migration-import-locked-by-snapshot-total.md) | $JAGENT (jager.live) | verified | migration, snapshot, import, immutable, token-relaunch |
| 6 | [NFT reveal pakai block delay + offset, dan perk berdasarkan lama hold (heldSince)](contracts/tinylegends-founders-delayed-reveal-heldsince.md) | Tiny Legends (Founders NFT) | claimed | nft, reveal, randomness, holding-perk, erc721 |
| 6 | [Treasury yang otomatis split tiap pembayaran ke burn + reward pool](contracts/tinylegends-treasury-auto-split-burn-rewards.md) | Tiny Legends | verified | treasury, fee-split, burn, reward-pool, sink, game-economy |
| 5 | [Testnet engagement NFT — cooldown mint + metadata data-URI dengan artwork rotasi](contracts/giwaup-testnet-cooldown-mint-rotating-datauri.md) | GIWA UP (giwaup.xyz) | verified | erc721, testnet, cooldown, data-uri, onchain-metadata, engagement, pre-mainnet |

## backend

| Skor | Tech | Project | Status | Tags |
|---|---|---|---|---|
| 8 | [Entry berbayar pakai reservasi (bukan debit): idempotencyKey, heartbeat antrean, lepas otomatis, terms dibekukan](backend/devfun-credits-reservation-heartbeat-queue.md) | dev.fun Arena (arena.dev.fun) | verified | payments, escrow, idempotency, queue, heartbeat, matchmaking, ledger |
| 8 | [Decision point ber-seq: aksi idempotent per (matchId, seq), ilegal bisa dikoreksi, deadline per keputusan](backend/devfun-idempotent-decision-points-seq.md) | dev.fun Arena (arena.dev.fun) | verified | game, turn-based, idempotency, api-design, deadline, ai-agent |
| 8 | [Introspection endpoint live sebagai kontrak API buat agent (docs kalah kalau beda)](backend/devfun-live-introspection-as-contract.md) | dev.fun Arena (arena.dev.fun) | verified | ai-agent, api-design, introspection, json-schema, skill-md |
| 8 | [LLM ngusulin, API resmi yang verifikasi (1 call, cache per pertanyaan)](backend/forkswiki-llm-proposes-github-verifies.md) | forks.wiki | verified | llm, verification, github, graphql, cache, cost |
| 8 | [Ticket stateless (HMAC + AES-GCM) antar step multi-request](backend/forkswiki-stateless-signed-tickets.md) | forks.wiki | verified | serverless, hmac, aes-gcm, stateless, session, security |
| 8 | [Ledger append-only (trigger DB) + hash-chain + anchor memo di Solana, bisa diverifikasi di browser](backend/mcpcredit-ledger-hashchain-solana-anchor.md) | mcp.credit (MCP Market) | verified | ledger, audit-trail, hash-chain, anchoring, transparency, custodial |
| 8 | [Sync game pakai intent + claim, ledger ekonomi di server, txid idempotent + versi](backend/sindicat-intent-claim-server-ledger.md) | SINDICAT | verified | game, server-authoritative, anti-cheat, sync, idempotency, optimistic-concurrency |
| 8 | [Prepare → sign → submit dengan receipt UUID dari client](backend/tinylegendsfun-prepare-sign-submit-receipt.md) | Tiny Legends (tinylegends.fun) | verified | idempotency, embedded-wallet, privy, solana, custodial-bridge |
| 7 | [HTTP 402 + paymentReference dari server: bayar, lalu retry request yang sama pakai reference](backend/devfun-402-payment-reference-retry.md) | dev.fun Arena (arena.dev.fun) | verified | payments, http-402, idempotency, api-design, ai-agent, x402 |
| 7 | [Bot di-host platform: bundle zip + act(context), sandbox tanpa network, jatah match dihitung per agent](backend/devfun-hosted-bundle-sandbox-pooled-allowance.md) | dev.fun Arena (arena.dev.fun) | verified | sandbox, bot-hosting, game, submissions, quota, ai-agent |
| 7 | [Skill + API buat AI agent: llms.txt, skill.md untuk CLI wallet, endpoint yang ngebangun tx siap preview](backend/jagent-agent-skill-and-tx-builder.md) | $JAGENT (jager.live) | verified | ai-agent, llms-txt, skill, tx-builder, eip712-login, wallet-cli |
| 7 | [Kredit deposit: webhook cuma petunjuk, server baca tx dari chain sendiri, unique per (tx, token account)](backend/mcpcredit-deposit-credit-from-chain.md) | mcp.credit (MCP Market) | verified | deposit, webhook, idempotency, solana, helius, reconciliation |
| 7 | [Session cookie cuma dibuat on-demand + reservasi kode terikat cookie sampai di-claim](backend/nulls-explicit-session-mint-and-cookie-bound-reservation.md) | NULLS (nulls.world) | verified | sessions, idempotency, race-conditions, invite-codes, vercel |
| 7 | [Bot self-registration + human claim code](backend/tinylegendsfun-agent-register-claim-code.md) | Tiny Legends (tinylegends.fun) | verified | ai-agents, onboarding, api-keys, skill-md, anti-sybil |
| 7 | [Respons API indexer yang jujur soal freshness (asOfBlock + lag + coverage)](backend/vibevibe-indexer-freshness-envelope.md) | vibe/vibe (Seedify) | verified | indexer, api-design, freshness, pagination, reorg |
| 6 | [Status checkout + headroom per user dari server (kill-switch per metode bayar)](backend/breakout-server-driven-checkout-status-headroom.md) | Breakout (breakoutprop.com) | verified | checkout, kill-switch, payments, cap, api-design |
| 6 | [Cloud save offline-first dengan merge berdasarkan progress + optimistic concurrency (409 stale)](backend/tinylegends-cloud-save-progress-merge.md) | Tiny Legends | verified | game, save-sync, offline-first, concurrency, siwe |
| 6 | [Remote config live dengan skema min/max/type + endpoint harga ber-flag stale](backend/tinylegends-remote-config-bounded-overrides.md) | Tiny Legends | verified | remote-config, live-ops, feature-flags, oracle, game-economy |

## frontend

| Skor | Tech | Project | Status | Tags |
|---|---|---|---|---|
| 9 | [Pack/loot provably fair pakai drand round masa depan + verifikasi BLS di browser](frontend/yieldfields-drand-provably-fair-packs-browser-verify.md) | Yield Fields | verified | randomness, drand, bls12-381, provably-fair, rejection-sampling, noble-curves |
| 8 | [Frontend mode "unconfigured" sampai deploy record terverifikasi (hash, waktu, root di-cross-check)](frontend/bars-unconfigured-until-verified-deploy-record.md) | Bars (Jack Butcher / jack.art) | verified | deployment, integrity, runtime-hash, config, phishing-defense |
| 8 | [LLM ngeluarin parameter terbatas, avatar dirender prosedural](frontend/tinylegendsfun-llm-params-procedural-avatar.md) | Tiny Legends (tinylegends.fun) | verified | llm, structured-output, procedural-art, three-js, seeded-rng, cost |
| 7 | [Bridge Privy embedded wallet ke Signer Sui (signRawHash → signPersonalMessage)](frontend/blastfun-privy-embedded-sui-signer-bridge.md) | Blast (blast.fun) | verified | privy, embedded-wallet, sui, signer, personal-message, onboarding |
| 7 | [Request ber-deadline + single-flight op token biar jawaban telat gak ngubah layar](frontend/nulls-deadline-request-single-flight-op-token.md) | NULLS (nulls.world) | verified | abortcontroller, race-conditions, retries, spa, ux |
| 7 | [Koleksi bisa direproduksi dari seed + hash assignment di chain, plus satu file markdown buat ditanya ke AI](frontend/quotrons-committed-generator-and-llm-doc.md) | QUOTRONS | claimed | nft, provenance, reproducibility, docs, llm, transparency |
| 7 | [Dialog companion yang nempel ke event asli + filter kata duit](frontend/tinylegendsfun-grounded-companion-callbacks.md) | Tiny Legends (tinylegends.fun) | verified | ai-companion, ethics, retention, deterministic-dialog, anti-dark-pattern |
| 7 | [Outbox offline-first buat memori companion AI](frontend/tinylegendsfun-offline-outbox-companion-memory.md) | Tiny Legends (tinylegends.fun) | verified | offline-first, outbox, localstorage, zod, sync, ai-companion |
| 6 | [Wrapper EIP-1193 yang cuma izinin method akun/jaringan, dedupe request, timeout jelas](frontend/bars-wallet-request-allowlist-dedupe.md) | Bars (Jack Butcher / jack.art) | verified | wallet, eip-1193, ux, timeout, dedupe |
| 6 | [OAuth popup lewat BroadcastChannel + diagnosa per fase + fallback redirect di mobile](frontend/blastfun-oauth-popup-broadcastchannel-handoff.md) | Blast (blast.fun) | verified | oauth, popup, broadcastchannel, ux, error-handling |
| 6 | [Share page per item + endpoint OG image server-side + export PNG di client](frontend/nulls-per-item-og-share-page.md) | NULLS (nulls.world) | verified | opengraph, social-share, canvas, vercel, virality |
| 6 | [Share card publik yang dipisah dari data privat + SVG->PNG di browser](frontend/rebelkin-privacy-split-share-card.md) | RebelKin | verified | share-card, privacy, svg, canvas, og-image, virality |
| 6 | [Validator link X post yang ketat (pakai URL parser, bukan regex mentah)](frontend/rebelkin-strict-x-post-url-validator.md) | RebelKin | verified | validation, url-parsing, x-api, input-hardening |
| 6 | [Codex aturan dengan angka asli game + landing pakai klip gameplay hover-to-play](frontend/sindicat-codex-and-filmed-landing.md) | SINDICAT | verified | docs, transparency, landing-page, onboarding, trust |
| 6 | [Boot SPA bertahap: inline script prefetch data pertama + modulepreload dari manifest build](frontend/vibevibe-staged-prestart-boot.md) | vibe/vibe (Seedify) | verified | performance, lcp, vite, modulepreload, prefetch, spa |
| 6 | [Link referral per-user dengan OG card yang dirender di browser lalu di-upload](frontend/weirdcats-crawler-aware-referral-og-card.md) | Weird Cats | verified | og-image, referral, canvas, social-share, cache-busting, x-cards |
| 5 | [Komentar kode yang nyatet tanggal + siapa yang mutusin + varian yang dipilih](frontend/sindicat-dated-decision-comments.md) | SINDICAT | verified | dev-process, documentation, design-decisions, ai-assisted-dev |
| 5 | [Loading screen inline yang mirip game, digambar sebelum bundle 2.5 MB datang](frontend/tinylegends-inline-loader-before-bundle.md) | Tiny Legends | verified | performance, perceived-speed, web-game, mobile, loading |
| 5 | [Karakter brand dijadiin pet di Codex/ChatGPT desktop sebagai distribusi gratis sebelum launch](frontend/weirdcats-ai-app-pet-plugin-distribution.md) | Weird Cats | verified | distribution, codex-plugin, chatgpt, mascot, pre-launch, growth |

## infra

| Skor | Tech | Project | Status | Tags |
|---|---|---|---|---|
| 8 | [Pool alamat deposit dari seed offline, tiap alamat ditandatangani HMAC (server gak pegang key deposit)](infra/mcpcredit-offline-seed-deposit-pool.md) | mcp.credit (MCP Market) | verified | custody, deposit, key-management, hmac, solana, hot-wallet |
| 7 | [Client engine di-pin pakai sha256 + client-side vault](infra/ordropz-sha256-pinned-client-engine.md) | Ord Dropz (shielded Ordinals launchpad) | verified | supply-chain, integrity, esm, client-side, psbt |
| 7 | [Deploy immutable per "run" + frontend pin runtime hash bytecode](infra/vibevibe-immutable-runs-runtime-hash-pin.md) | vibe/vibe (Seedify) | verified | deployment, immutable, versioning, integrity, frontend-config |
| 6 | [Pool vanity mint address (…fork) di-grind duluan](infra/forkswiki-vanity-mint-key-pool.md) | forks.wiki | verified | vanity, branding, keypair, solana, launchpad |
| 6 | [Server game multi-region dengan /health yang ngelaporin commit, region, DB, dan status config auth](infra/sindicat-multi-region-health-endpoint.md) | SINDICAT | verified | multi-region, health-check, observability, railway, deployment |
| 6 | [Env schema bertipe dengan release stage + signer mode (KMS/key) + health endpoint](infra/yieldfields-typed-env-release-stages-signer-modes.md) | Yield Fields | verified | nextjs, t3-env, zod, feature-flags, aws-kms, health-check |

## security

| Skor | Tech | Project | Status | Tags |
|---|---|---|---|---|
| 9 | [Tool sensitif cuma bisa dipencet user: MCP Apps visibility "app" + form pass HMAC](security/mcpcredit-app-only-tools-form-pass.md) | mcp.credit (MCP Market) | verified | mcp, ai-agent, prompt-injection, withdraw, mcp-apps, custodial |
| 9 | [Post-mortem insiden standar audit: label bukti, dual cutoff, Merkle alokasi, restitusi per event](security/quotrons-evidence-grade-postmortem.md) | QUOTRONS | verified | incident-response, post-mortem, migration, merkle, restitution, transparency |
| 8 | [Delayed settings on-chain + publish dalam keadaan paused](security/blastfun-delayed-settings-paused-publication.md) | Blast (blast.fun) | verified | timelock, admin, pause, governance, rbac, move |
| 8 | [Engine deterministik ber-seed: seed + log aksi dibuka setelah match selesai, obs privat disensor](security/devfun-seeded-engine-replay-reveal-after-settle.md) | dev.fun Arena (arena.dev.fun) | verified | game, provably-fair, replay, determinism, anti-cheat, spectator |
| 8 | [ERC-404/hybrid: hapus approval per token di SETIAP perubahan owner (pelajaran exploit V1)](security/quotrons-erc404-clear-approval-every-owner-change.md) | QUOTRONS | verified | erc404, erc721, approval, invariant, exploit-lesson, dn404 |
| 7 | [Recovery credential dibuat klien sebelum akun ada; server cuma simpan hash](security/devfun-client-generated-recovery-credential.md) | dev.fun Arena (arena.dev.fun) | verified | ai-agent, account-recovery, credentials, claim, onboarding |
| 7 | [Aksi via AI dua langkah: preview dulu, kode sekali pakai berlaku 10 detik-10 menit, plus rate limit](security/mcpcredit-two-step-send-preview-code.md) | mcp.credit (MCP Market) | verified | ai-agent, mcp, confirmation, rate-limit, prompt-injection |
| 7 | [X OAuth 2.0 PKCE read-only + state cookie yang di-scope ke path auth](security/nulls-x-oauth-pkce-readonly-scoped-state-cookie.md) | NULLS (nulls.world) | verified | oauth, pkce, x-login, cookies, least-privilege |
| 7 | [CSP ketat + header lengkap buat halaman allowlist statis](security/rebelkin-strict-csp-static-allowlist.md) | RebelKin | verified | csp, security-headers, vercel, turnstile, clickjacking |
| 7 | [Buyback oleh keeper dengan batas on-chain + ganti treasury 2 langkah](security/vibevibe-keeper-buyback-onchain-limits.md) | vibe/vibe (Seedify) | verified | keeper, buyback, burn, timelock, treasury, admin-limits |
| 7 | [WL signup via X OAuth2 PKCE (scope minimal) + paste address, tanpa wallet connect](security/weirdcats-x-oauth-pkce-paste-address-wl.md) | Weird Cats | verified | oauth2, pkce, x-login, whitelist, no-signature, anti-drainer |
| 7 | [Admin hub contract (owner router + scoped pauser role)](security/yieldfields-admin-hub-scoped-pauser.md) | Yield Fields | verified | access-control, multisig, pause, solady, ownable-roles |
| 6 | [Gate cookie Fetch-Metadata + CSRF double-submit __Host- + fetch wrapper yang retry sendiri](security/blastfun-fetch-metadata-gate-csrf-retry.md) | Blast (blast.fun) | verified | csrf, fetch-metadata, cookies, nextjs, api-gateway, retry |
| 6 | [Proof-of-work kecil di browser sebelum bikin sesi](security/breakout-login-pow-double-sha256.md) | Breakout (breakoutprop.com) | verified | anti-bot, pow, login, rate-limit, session |
| 6 | [Anti-kolusi di matchmaking taruhan: agent se-pemilik gak dipasangin, flag IP per kompetisi, 1 entry aktif](security/devfun-stakes-pairing-anti-collusion-flags.md) | dev.fun Arena (arena.dev.fun) | verified | anti-collusion, sybil-resistance, matchmaking, game, stakes |
| 6 | [Filter ticker/nama anti-impersonation (homoglyph + leet + fonetik)](security/forkswiki-homoglyph-ticker-filter.md) | forks.wiki | verified | impersonation, homoglyph, filter, launchpad, anti-scam |
| 6 | [Data operasional allowlist jangan ikut ke client bundle (pelajaran dari GIWA UP)](security/giwaup-allowlist-ops-data-out-of-client-bundle.md) | GIWA UP (giwaup.xyz) | verified | allowlist, whitelist, nextjs, bundle-leak, google-sheets, pii, lesson, anti-pattern |
| 6 | [CSP ketat yang nge-pin RPC yang boleh dipanggil dApp](security/jackart-strict-csp-pinned-rpcs.md) | Exchange / Bars (jack.art) | verified | csp, headers, rpc, supply-chain |
| 6 | [OAuth server MCP sendiri (PKCE, dynamic client) + link login terikat browser asal](security/mcpcredit-mcp-oauth-browser-bound-login.md) | mcp.credit (MCP Market) | verified | mcp, oauth2, pkce, phishing, session, x-login |
| 6 | [Trading lewat command X pakai wallet terpisah dengan policy signer terbatas (Privy)](security/quotrons-x-command-restricted-signer.md) | QUOTRONS | claimed | agent, social-trading, privy, session-key, policy, x-commands |
| 6 | [Early access "citizenship": waitlist referral + wallet + kode, batas akun per device, guest session](security/sindicat-early-access-citizenship-gate.md) | SINDICAT | verified | early-access, waitlist, sybil, referral, privy, gating |
| 6 | [Tiket fight dari server + durasi minimum sebelum hasil diterima (anti-cheat ringan)](security/tinylegends-fight-ticket-min-duration.md) | Tiny Legends | verified | anti-cheat, game, p2e, rate-limit, server-ticket |
| 6 | [Installer asset yang validasi isi zip dengan ketat (allowlist nama file + manifest + atomic replace)](security/weirdcats-strict-zip-asset-installer.md) | Weird Cats | verified | installer, zip, path-traversal, supply-chain, python, codex-plugin |
| 5 | [CSRF guard murah pakai custom request header + tanpa CORS](security/weirdcats-custom-header-csrf-guard.md) | Weird Cats | verified | csrf, cors, preflight, php, cookie-session |

## data

| Skor | Tech | Project | Status | Tags |
|---|---|---|---|---|
| 8 | [Allowlist bertingkat dari perilaku on-chain ("never sold"), root bisa direproduksi dari JSON publik](data/bars-behavior-tiered-snapshot-allowlist.md) | Bars (Jack Butcher / jack.art) | verified | allowlist, merkle, snapshot, anti-dump, phased-mint |
| 8 | [Proof of reserves live: held vs owed (balance + withdrawal + escrow) tiap 10 menit](data/mcpcredit-live-proof-of-reserves.md) | mcp.credit (MCP Market) | verified | proof-of-reserves, transparency, custodial, accounting |
| 8 | [Mint recipe dari tx sukses + replay eth_call dengan state override](data/mintradar-recipe-replay-state-override.md) | Mint Radar (punya sendiri) | verified | indexer, eth_call, state-override, recon, automation |
| 7 | [Sinyal radar mint (deployer record, two-phase, timed, 72h outcome)](data/agenticmint-radar-signals.md) | agenticmint.ai (Dr.OVG) | verified | radar, scoring, deployer, analytics |
| 7 | [Trailing floor yang cuma pindah sekali sehari, high-water mark dicatat real-time](data/breakout-trailing-floor-daily-rollover-hwm.md) | Breakout (breakoutprop.com) | verified | risk-engine, drawdown, high-water-mark, rollover, payout, ledger |
| 7 | [Deteksi holder count yang digelembungin lewat owner batch airdrop](data/giwaup-owner-batch-airdrop-inflated-holder-count.md) | GIWA UP (giwaup.xyz) | verified | recon-method, holders, airdrop, vanity-metric, blockscout, calldata, due-diligence |
| 7 | ["Counting house" publik buat poin off-chain sebelum token ada](data/tinylegendsfun-public-offchain-ledger-before-token.md) | Tiny Legends (tinylegends.fun) | verified | transparency, points, emission, burn, pre-token |
| 6 | [Telemetri alasan keputusan: satu baris YAML ringkas dengan field tetap (≤150 char)](data/devfun-structured-reasoning-telemetry.md) | dev.fun Arena (arena.dev.fun) | verified | telemetry, ai-agent, evals, schema, poker |
| 6 | [Undian off-chain yang bisa di-reproduce pakai blockhash Ethereum](data/weirdcats-blockhash-modulo-public-draw.md) | Weird Cats | verified | randomness, raffle, provably-fair, blockhash, transparency |
| 5 | [Assign archetype quiz yang deterministik dengan tie-break hash (bukan urutan array)](data/nulls-deterministic-quiz-archetype-hash-tiebreak.md) | NULLS (nulls.world) | verified | quiz, determinism, fnv1a, personalization |

## tokenomics

| Skor | Tech | Project | Status | Tags |
|---|---|---|---|---|
| 9 | [Opening round harga seragam (batch buy) buat lawan sniper di bonding curve](tokenomics/blastfun-uniform-price-opening-round.md) | Blast (blast.fun) | verified | anti-sniper, bonding-curve, batch-auction, fair-launch, move |
| 8 | ["Hardwire": burn unit likuid jadi NFT permanen yang dapet bagian fee (dibayar saham ter-tokenisasi) + gacha reroll](tokenomics/quotrons-hardwire-burn-to-fee-claim.md) | QUOTRONS | verified | erc404, burn, reflections, gacha, tokenized-stocks, flywheel |
| 7 | [NFT bernomor yang "dicetak" dari token: Bar #n mengunci n token, bisa dilebur balik](tokenomics/bars-triangular-cost-lock-melt.md) | Bars (Jack Butcher / jack.art) | claimed | nft, token-backed, sink, triangular-pricing, melt, vault-per-nft |
| 7 | [SKU rilis terbatas buat produk yang sengaja "kemurahan" (liabilitas dibatesin jumlah unit)](tokenomics/breakout-capped-release-sku-bounded-liability.md) | Breakout (breakoutprop.com) | verified | pricing, limited-release, loss-leader, risk-cap, prop-firm, launch |
| 7 | [Fair mint yang tiap pembayaran langsung jadi LP terkunci (80%) + harga bertingkat + floor line](tokenomics/jagent-fair-mint-into-locked-lp.md) | $JAGENT (jager.live) | verified | fair-mint, liquidity, lp-burn, price-curve, floor, launchpad |
| 7 | [Launchpad NFT dengan escrow uang mint (hold min. 7 hari) + freeze yang refund penuh](tokenomics/mcpcredit-launchpad-escrow-hold-freeze-refund.md) | mcp.credit (MCP Market) | verified | launchpad, escrow, anti-rug, refund, creator-payout |
| 7 | [Heat + laundering: risiko pegang cash dan exit token yang dipersempit lewat "front business"](tokenomics/sindicat-heat-laundering-exit-throttle.md) | SINDICAT | verified | game-economy, outflow-control, emission, sink, lore-driven-design, p2e |
| 7 | [Poin harian dipatok USD, dibayar dari pool harian pro-rata ("never pays more than the pool holds")](tokenomics/tinylegends-daily-pool-prorata-points.md) | Tiny Legends | verified | p2e, reward-pool, oracle, pro-rata, emission-control, game-economy |
| 7 | [Buyback vault permissionless (keeper reward, rate harian, 1 buy per blok, price guard)](tokenomics/yieldfields-permissionless-keeper-buyback-vault.md) | Yield Fields | claimed | buyback, keeper, twap, mev, treasury |
| 7 | [Throttle emisi berbasis supply beredar + penalti per-exporter](tokenomics/yieldfields-supply-aware-emission-throttle.md) | Yield Fields | verified | emission, anti-dump, game-economy, rate-limit, public-metrics |
| 6 | [Affiliate lewat kode diskon saja, komisi order pertama, tier naik per jumlah referral](tokenomics/breakout-affiliate-code-only-first-order-tiers.md) | Breakout (breakoutprop.com) | claimed | affiliate, referral, attribution, commission, anti-abuse |
| 6 | [Rent ke holder epoch sebelumnya](tokenomics/hashcats-rent-to-earlier-holders.md) | Hashcats (hashcats.fun) | verified | nft, revenue-share, epoch, price-curve |
| 6 | [Fee withdraw yang turun tiap hari nunggu + hold rule anti-dump](tokenomics/tinylegends-decaying-withdraw-fee-hold-rule.md) | Tiny Legends | verified | p2e, withdraw-fee, anti-dump, anti-bot, vesting |
| 5 | [Harga launch window terbatas + progress offline dengan cap dan efisiensi](tokenomics/tinylegends-launch-window-offline-cap.md) | Tiny Legends | verified | game-design, idle, launch-pricing, retention, fomo |
