# Gerolamino status (2026-12-22; ledger P0 2026-10-29, P2 counters and P3 CEK parity 2026-11-02)

Gerolamino is a standalone Cardano node for the browser, shipped as a Chrome MV3 extension. This page records
why it was rebuilt, what works, what was measured, what is missing, and the problems found in the libraries it
depends on.

## Current (2026-12-22)

- `main` at tag `0.4.0`, release **0.4.0** (`gerolamino-0.4.0.zip`): resource mode `light`/`medium`/`heavy` (1/2/4 workers, idle 15 s / 60 s / never) in settings and the node runner; the new Gerolamo logo; dApp Blockfrost adapter `capability()`/`schema()`; reference public relay `wss://n2n.onchainapps.io/ws-n2n` (subprotocol `cardano-n2n.v1`), which is N2N and **not** Gerolamo's `/preprod/ws` Blockfrost JSON stream.
- **Gerolamo backend (2026-12-04)**: public preprod Blockfrost base `https://n2n.onchainapps.io/preprod/api/v0` (index profile `medium`, 127 endpoints, `/schema`), payment-credential lookup `/addresses/credential/{56-hex}/utxos`, edge rate limits (50 req/s; submit 5 req/s), profile-masked endpoints answer 400. The dApp adapter throws `GerolaminoHttpError` with `kind` `RATE_LIMIT` / `PROFILE_MASKED` / `HTTP_ERROR`, carrying `status`/`body`/`path`.
- Companion branch `gerolamo-ws-preview` `e5342b2` (same monorepo): Effect v4 API updates — `catch`/`die`, `timeoutOrElse`, `Duration` metrics, `NetworkSlotClock` (`NETWORK`, `NETWORK_MAGIC`).
- **cardano-node 11.2.4 Mithril snapshot (2026-12-24):** aggregator's preprod ancillary archive (482 MB → 1.12 GB tar) decompresses again; `decompressZstd` fed fzstd in 1 MiB chunks because its 32-bit bit offsets overflowed past ~256 MiB compressed and threw `invalid zstd data`. Verified the real 11.2.4 archive end to end: tar extraction finds `ledger/142300791/{meta,tables,state}`, ancillary manifest signature verifies under the preprod key, `tables` SHA-256 matches, and streaming MemPack decode reads 1,000 entries with 0 errors.
- Suite on this tree: **215 tests, 209 pass, 6 skip (network-gated chunk fixtures), 0 fail, 1328 expects**, `tsc --noEmit` clean, build PASS (now 216 tests: 210 pass / 6 skip / 0 fail, 1331 expects).
- **Chrome Web Store submission prep (2026-12-23):** default settings now `preprod` + public relay `wss://n2n.onchainapps.io/ws-n2n` so a fresh install works with no local Gerolamo; manifest description trimmed to 108 chars (store limit 132); `bun run zip` writes `gerolamino-webstore.zip` (2.7 MB, 29 files, `manifest.json` at root, version 0.4.0 from `package.json`); listing kit `docs/STORE_LISTING.md`, privacy policy `docs/PRIVACY.md`, 1280×800 screenshots in `store/screenshots/`. Gates: `tsc` clean, 209 pass / 6 skip / 0 fail, build 4794 KiB JS; browser e2e on Brave against `wss://n2n.onchainapps.io/ws-n2n` (`preprod`, chunk start): PASS, 956 blocks stored, 1889 UTxO, `consoleErrors: []`. **Submitted for review 2026-12-23** and **published 2026-12-25** (item `dejnckflanbfcdkmilbhkjlaligcadbo`, auto-publish on; listing live at `https://chromewebstore.google.com/detail/gerolamino/dejnckflanbfcdkmilbhkjlaligcadbo`, v0.4.0, offered by `Harmonic Labs`, developer email `dev@onchainapps.io`, 1 user; broad-host-permission in-depth review passed).

## Role and scope (2026-10-22)

Gerolamino is the light member of the Gerolamo family, not a smaller copy of all of it.

- **What it is.** A data and information node: it follows the chain, verifies what it receives, keeps it in
  OPFS and answers questions about it. It may later act as a relay for other browser peers.
- **What it is not.** It will never host a stake pool. Block production, KES keys and leader schedules stay in
  Gerolamo.
- **Default use.** Most people will sync from the tip. That path must stay fast, small and dependable. Starting
  from an immutable chunk or a Mithril-certified point are welcome extras, never requirements for the
  default path; the local UTxO projection (P0, 2026-10-29) runs on every path and carries its coverage.
- **Relay default (2026-12-23, Chrome Web Store build).** The default is `preprod` with the public preprod relay
  `wss://n2n.onchainapps.io/ws-n2n`, so a fresh install works with no local node. Local Gerolamo is still
  `ws://127.0.0.1:3004/n2n` (`preview`); setup: `docs/RUN_LOCAL_GEROLAMO.md`; extension: `docs/INSTALL_EXTENSION.md`.
  The historical `192.168.1.173:3004` evidence below is a reference deployment, not a requirement.
- **Look and feel.** The UI follows Gerolamo's desktop app (Electrobun, `gerolamo/desktop`), simpler and
  lighter: same dark theme, red-to-orange accent, cards, progress ring and badges. It does not follow the old
  web dashboard. Gerolamino builds it in plain TypeScript and CSS, because it takes no third-party runtime
  packages (no Solid, no Tailwind).

## Why it was rebuilt

The first Gerolamino (HarmonicLabs/gerolamino `main`, May 2026) was an Effect v4 monorepo. It used Haskell
`lsm-tree` compiled to WebAssembly with GHC's WASM backend for storage, and Rust crates compiled to WASM for the
multiplexer and crypto. It reached peers through a websockify proxy in front of a cardano-node relay.

On 2026-10-16 we ran it against Gerolamo's native N2N-over-WebSocket bearer:

- **Network: worked.** Handshake (version 15), intersection, rollback, and 6 215 blocks streamed in three minutes.
- **Storage: failed.** Every block write failed inside its WASM LSM store, whose session never opened in
  genesis mode.
- **Before that, a silent stop.** Effect API drift stopped the sync before the socket opened: a renamed
  `timeoutOrElse` option threw.
- **Build.** The storage layer can only be built through Nix and the GHC WASM toolchain.

The decision was to rebuild it in pure TypeScript on the HarmonicLabs libraries, with no Haskell, no WASM, no
Effect and no third-party runtime packages, and the chain kept in OPFS. Gerolamino stays its own codebase. It
does not import Gerolamo; the pieces it shares in spirit (chunk format, header checks, Mithril verification) are
ported and owned here.

## What works

| Area | State |
|---|---|
| N2N over WebSocket | handshake (v14/v15, initiator-only), chain-sync, block-fetch, keep-alive, tx-submission |
| Header checks | hash and parent link, operational certificate, KES, VRF against the epoch nonce (Praos, TPraos), leader eligibility |
| Body checks | body hash and size against the header; only verified, linked blocks are stored |
| Storage | cardano-node immutable chunk files in OPFS, byte-identical to cardano-node's; resume and rollback across chunk boundaries |
| Local UTxO ledger | P0 UTxO projection from verified blocks: per-block OPFS diff log, digest chain, resume/rollback, coverage on every local UTxO answer; P2 fees/deposits/withdrawals/stake/gov counters persist in `snapshot.json` and replay from real preview blocks; P3 phase-2 scripts run on the ledger's CEK with named cost models (9 real preview fixtures, exact budgets) |
| Start modes | relay tip, newest complete chunk, Mithril-certified point; a stored tip always wins |
| Mithril | full certificate-chain verification to genesis (STM multi-signatures, BLS12-381, genesis ed25519), Merkle root of the cardano-database digests, chunk digests |
| Extension | service worker keeps the offscreen node alive and recreates it; popup in the desktop app's look (sync ring, epoch bar, tip tiles, verification cards, storage, recent blocks; settings, tx submission, wipe; "Open in a tab" for a wide view) |
| Dependencies | runtime `@harmoniclabs/*` only (plus ledger-ts's transitive `@noble/*`); the build fails on anything else |

## Volatile store (2026-10-28)

Blocks within k slots of the tip are no longer written into the immutable chunk files. They live in
`gerolamino/<network>/volatile` (one `v-<slot>.blk` file per block, header hash + block bytes) and are
promoted to the chunk writer only when they are k slots behind the tip (`promoteOlderThan(h.slot - k)`).
A rollback inside the k window therefore truncates volatile files only; chunk files are rewritten only
when a rollback crosses the k boundary. Resume reads the chunks first, then the volatile store, and starts
at the volatile tip when it is newer. Files under the volatile path: at most about k slots of blocks.

Live (Brave, `scripts/e2e-chrome.ts --start chunk --relay ws://192.168.1.173:3004/n2n`, 2026-10-28): PASS.
The immutable directory held one chunk (29295), the volatile store the newer blocks; after closing and
recreating the offscreen document the node resumed at the volatile tip (126555200) with no block lost
(34 stored before, 36 after), and the popup showed 41 blocks with tip slot 126555407.

## Peer-backed Blockfrost queries (2026-10-28)

A Blockfrost GET the local index cannot answer goes to the main relay first. When that peer cannot answer (no
light query, timeout, connection closed, 5xx, or an announcement without `blockfrost`), the query fails over to
an extra Gerolamo peer that speaks the light query: peers that announce `blockfrost` come first, version-0 peers
(no announcement) are probed last, and each peer's announced rate/window is honoured (a rate-limited peer is
skipped, not failed). The answer names the peer that actually answered (`peer`), and a 503 is returned only when
no peer answers. Code: `src/node/queryRouter.ts`; runner candidates: main node first, then watchers
(`src/node/runner.ts` `queryCandidates`).

Live (Bun, `scripts/query-failover-smoke.ts`, 2026-10-28): main relay `ws://127.0.0.1:9999/n2n` dead, extra
`ws://192.168.1.173:3004/n2n`: `/addresses/{addr}/utxos` 200 (peer `ws://192.168.1.173:3004/n2n`), `/epochs/latest`
200 (epoch 1465), `/blocks/1000` 200 (height 50). PASS.

## Local UTxO ledger (2026-10-29)

Every verified block feeds a local UTxO ledger in `gerolamino/<network>/ledger`: one
`b-<10-digit slot>-<hash8>.ldiff` file with created outputs, spent inputs (collateral only for phase-2
invalid transactions), unknown inputs and a digest chain, plus a `manifest.json` written last. Resume
replays the diffs in slot order and checks `prevDigest`/`digest`; rollback reverses diffs newer than the
target slot and deletes their files. Coverage is first-class: `/txs/{hash}/utxos` and
`/utxo/{txhash:index}` answer locally only while the ledger covers the transaction and is not stale, with
`ledger: { startSlot, kind, tipSlot }`; `/addresses` answers locally only at coverage 0. A decode or write
failure marks the ledger stale (never the chain store) and stale answers relay to the peer. The popup
Storage card and Trust card show ledger blocks/UTxO/coverage; wipe removes the ledger too.

Live (Brave, `scripts/e2e-chrome.ts --start chunk --relay ws://192.168.1.173:3004/n2n`, 2026-10-29): PASS.
First phase: 26 ledger blocks, 41 created outputs, 32 spent inputs, 33 UTxO, coverage start slot 126614888,
digest `1e88f6c2...`. `/txs/26da193d.../utxos` local 200 with coverage tip 126615857 and 2 outputs;
`/utxo/26da193d...:0` local 200. Offscreen document closed and recreated: 38 ledger blocks, digest
`7efbc563...`, no stale state, chain resumed at the stored tip. Unit gates cover apply/spend/resume/rollback,
digest chain, torn manifest, stale detection, same-slot branch replacement and stale local-answer refusal.

## Not being fooled by peers (2026-10-23)

Signature checks stop a peer from forging blocks. These checks stop it from lying in other ways.

| # | Check | What it catches | Code | Live test |
|---|---|---|---|---|
| 1 | Freshness and density | a stale tip; a private fork from a small pool (too sparse, too few pools) | `src/node/trust.ts` | `scripts/trust-smoke.ts`: fresh, density 0.63 to 0.78, about 40 pools |
| 2 | Trust panel | shows each fact as verified, trusted (still the peer's word) or warning | `src/extension/trustView.ts` | popup Trust card |
| 3 | Several peers | withheld or different blocks, a stale main peer; failover to the longer chain, rollback to the common block on a fork, a peer serving bad headers dropped | `src/node/crossCheck.ts`, `peerWatch.ts`, `runner.ts` | `scripts/peers-smoke.ts`: 3039 and .173 agree; dead main peer replaced in 20 s |
| 4 | Stake and nonce | the leader stake from Mithril's certified distribution (artifact N - 2 for epoch N), peer figures compared with it; the nonce confirmed by distinct pools' VRF proofs and by other peers | `src/mithril/stake.ts`, `browserNode.ts` | `scripts/stake-smoke.ts`: 646 pools certified, 0 mismatches, nonce confirmed by 48 pools and 2 of 2 peers |
| 5 | Mithril proofs for relayed answers | a made-up transaction or a wrong block height in a relayed `/txs/{hash}` answer | `src/mithril/txProof.ts`, `src/node/txProofCheck.ts` | `scripts/txproof-smoke.ts`: proven in blocks 4785195 to 4785209 |

Settings: extra relays (up to 4), "Check pool stake with Mithril" and "Check relayed transaction answers with
Mithril proofs" (both on by default). A first Mithril check walks the certificate chain to genesis (331
certificates on preview, about 3 minutes in Bun); later checks stop at certificates already verified.

All five in the browser (Brave, `scripts/e2e-chrome.ts --start mithril --relay ws://127.0.0.1:3039/n2n
--extra ws://192.168.1.173:3004/n2n --trust`, 2026-10-23): PASS. Mithril start: 332 certificates to genesis in
143 s (19 s verifying), certified point slot 126074844; stake certified for epoch 1459 after 1 more certificate
(1.3 s); 507 headers and 507 leader checks, 0 bad; nonce confirmed by 47 pools and 2 of 2 peers; .173 agrees;
a relayed `/txs` answer proven in blocks 4782420 to 4782434.

Follow-ups:
- Done 2026-10-23: the Mithril start took about 6 minutes more downloading the cardano-database digests (10 MB;
  the aggregator sends about 27 KB/s). A Gerolamo peer now serves them from its own chunk files (light query
  request 10, `digests` capability; it hashes its store once, 149 s for preview's 15 GB, and keeps a cache), the
  download runs during the certificate walk, and the list must reproduce the certified Merkle root. Setting
  "Mithril files from": Gerolamo peer (default) or Mithril aggregator (direct, no peer needed); a peer without
  digests, or with wrong ones, falls back to the aggregator. Mithril start in Bun: 69 s (was about 9 minutes).
- Done 2026-10-29: the anchor is written next to the chunk files (`mithril-anchor.json`) when the Mithril start
  verifies; a resume reads it and the Trust card shows "Mithril-certified, resumed" (verified) while the stored
  chain still reaches that slot. Brave `scripts/e2e-chrome.ts --start mithril`: anchor slot 126584621 written,
  after reopen `startMode` resume-mithril with the same anchor slot, stored 42 → 50 blocks.

## Storage management (2026-11-10)

OPFS is per network, and the popup now shows it: `storage-list` walks `gerolamino/<network>/*` and returns
bytes, file and chunk counts per network (directories without a chain/ledger part, such as `mithril-certs`, are
skipped), and `wipe-network` deletes one named network's four directories and restarts the node if it was the
active one. The Storage card renders one row per network with a two-click delete. Preview and preprod can
therefore coexist, and a testnet can be purged without touching the other.

## dApp API (2026-10-23)

`window.cardano.gerolamino`, CIP-30 style, for web pages: `enable()` with a per-site approval window, network
id, tip, Trust checks, Blockfrost queries answered locally or by the Gerolamo peer (with Mithril proofs on
transactions) and `submitTx`. Local UTxO answers carry `ledger: { startSlot, kind, tipSlot }`; the Trust card
has a "Local UTxO" row (verified at coverage 0, trusted for partial verified-start, warning when stale). No
keys, so no signing. Spec and examples in `docs/DAPP_API.md`; demo page `examples/dapp-demo.html`
(`bun scripts/serve-demo.ts`); browser test `scripts/e2e-chrome.ts --dapp` (PASS in Brave: allow, calls, deny
on a second site).

## Measured

All live runs were against Gerolamo's preview relay, `ws://192.168.1.173:3004/n2n`.

| Run | Result |
|---|---|
| `bun test` | 184 pass, 0 fail (1361 expects, 35 files); `tsc` clean; ledger P0/P2/P3 tests included, 2026-11-02 |
| Smoke, newest-chunk start, 60 s | 517 headers verified (crypto 517 / 0, leader 517 / 0), 516 bodies checked and stored in 4 chunks, 8.6 headers/s |
| Smoke, tip start, 120 s | follows the tip; one real rollback undone correctly |
| Smoke, Mithril start | 325 certificates verified to genesis, 87 165 digests reproduce the certified Merkle root, then 552 / 552 headers |
| Chrome for Testing 155, headless | verified blocks in OPFS after 2.8 s; offscreen document closed and recreated, resumed from the stored tip; popup refuses a malformed transaction |
| Brave e2e, chunk start, ledger P0 | 26 ledger blocks, 33 UTxO, coverage 126614888; `/txs/{hash}/utxos` and `/utxo/{ref}` local with coverage; resume after reopen 38 ledger blocks, digest preserved, PASS (2026-10-29) |
| Brave e2e, chunk start, CEK build | 36/36 headers (crypto + leader OK), 35 ledger blocks, 98 UTxO, coverage 126973467; offscreen recreate resumed at 126974629 (40 blocks); popup 44 blocks/105 UTxO; local tx/UTxO plus relay query PASS (2026-11-02) |
| Mithril cross-check against Gerolamo's verifier | 1 757 cases, all agree, including tampered certificates (flipped signature, key, stake, message, previous hash) |
| Mithril chain walk | cold 47–51 s (network-bound, one certificate at a time); warm certificate cache 7–8 s; verification alone 5–7 s for 325 certificates |
| Mithril start in the extension, warmed OPFS cache (2026-11-09, `--profile-dir` reuse) | 350 certificates to genesis: cold 58.6 s (0 cached) -> warm 8.9 s (350 of 350 from the cache), anchor slot 127604159 written and resumed; verification alone 5.9–6.7 s |

The browser e2e drives Chrome over the DevTools Protocol with a small client in `scripts/lib/cdp.ts`; no Playwright
or Puppeteer.

## Speed

Header checks cost about 110–170 ms in Bun and 180–290 ms in Chrome. The default ed25519 and VRF in
`@harmoniclabs/crypto` are BigInt implementations at 40–65 ms per operation. That is fine at the tip and slow
from genesis, about 8.6 headers/s.

The fix stays inside the HarmonicLabs libraries. `@harmoniclabs/crypto` ships a strict port of noble's ed25519
under `dist/noble/ed25519.js` that verifies in about 1 ms; Gerolamo's header validation already uses it. The VRF
can be rebuilt on the same curve code.

## Not done

- Full ledger rules (fees/deposits, stake delegation, governance, epoch rewards) and phase-2 script execution
  are P2/P3; P0 is a UTxO projection with coverage only. P2 core value/fee/input checks are in
  `src/node/ledgerRules.ts`; P2 protocol counters (fees, deposits, withdrawals, treasury, stake/gov registrations
  and delegations) persist in `snapshot.json`, replay from real preview blocks and roll back with diffs; P3 runs
  the ledger's CEK (`src/node/plutus/cek.ts`) with ParamName cost models (`costs.ts`) and the TxInfo/ScriptPurpose/
  ScriptInfo bridge with declared-budget and unit-return checks (`plutusEval.ts`, `phase2Context.ts`). Nine real
  preview fixtures reproduce the ledger's exact spent units and verdicts (`test/phase2Parity.test.ts`).
  Full epoch/stake-rule, epoch-reward and remaining Conway cross-era parity is still in progress.
- P1 snapshot base is from local files, the Gerolamo peer's raw `tables`/`meta` routes, or the Mithril aggregator archive; signed ancillary manifest check, streaming MemPack decoder and `snapshot.json` are wired through the popup. A separate start-mode switch is not needed because the installed base resumes automatically.
- The ledger diff set above a snapshot base is compacted on demand (`compactTo`); there is no automatic
  compaction threshold yet.
- OPFS ledger retries after a stale marker rebuild from the first verified start or the snapshot base.
- The epoch nonce is confirmed, not computed: computing it needs the whole previous epoch's headers.
- Preprod works end to end (0.3.0 notes: 194 headers verified, 0 bad; local ledger 730 UTxO; the dApp sees `network: "preprod"`); the reference public preprod relay is `wss://n2n.onchainapps.io/ws-n2n`, and `--start chunk` is the e2e recipe that passes against it.
- Real signed transaction submission is untested.
- Byron headers are verified (hash/parent link, OBFT block signature and genesis delegation); Byron ledger effects are outside P0/P2.
- Session counters reset when the offscreen document is recreated (the ledger survives in OPFS).

## Problems found in the HarmonicLabs libraries

Each is pinned by a test here and worked around in Gerolamino's own code.

1. **`@harmoniclabs/crypto` 0.3.1, ed25519 (`verifyEd25519Signature_sync`).**
   - **Forgery.** With the identity public key (`01 00…00`), the signature R = identity, S = 0 verifies for
     any message.
   - **Too lenient.** It accepts S + ℓ (malleable), non-canonical point encodings, and small-order keys and R.
   - **Bad lengths.** It throws instead of returning false.
   - **Wrong typings.** `verifyEd25519Signature` is typed with the argument order `(publicKey, signature,
     data)`, but runs the sync function `(signature, message, publicKey)`.
   - **Workaround here.** Gerolamino uses a strict check with dalek `verify_strict` semantics. Gerolamo's
     header path uses the bundled noble port and is not exposed.
2. **`@harmoniclabs/crypto` 0.3.1, VRF.** `VrfProof03.verify` accepts a non-canonical response scalar (s + ℓ),
   which libsodium rejects.
3. **`@harmoniclabs/crypto` 0.3.1, BLS12-381.** `bls12_381_G1_uncompress` / `G2_uncompress` accept x ≥ p
   (reduced mod p), where blst returns BAD_ENCODING. This is also a Plutus-builtin conformance issue.
4. **`@harmoniclabs/crypto`, missing pieces.**
   - No blake2s; implemented in `src/mithril/blake2s.ts`.
   - No multi-scalar multiplication; Pippenger in `src/mithril/bls.ts` cut a 56-signer aggregation from 686 ms
     to 58 ms.
   - The package index is CommonJS and bundles every algorithm; `src/mithril/hl.ts` imports modules directly,
     205 KB instead of 310 KB.
5. **`@harmoniclabs/ouroboros-miniprotocols-ts` 0.0.5-dev7, handshake.**
   - `HandshakeClient.propose(versionTable)` never recognises a version table: `isVersionTableMap` checks the
     string keys of `Object.keys` with a number-only guard. It then throws
     `VersionData :: invalid networkMagic: undefined`.
   - The default proposal stops at version 14.
   - Gerolamino sends its own proposal (`src/node/handshake.ts`).
6. **`@harmoniclabs/crypto` 0.3.1, SHA-256 length.** `sha2_256_sync` pads with a 32-bit bit-length; inputs over
   512 MB hash incorrectly (preview `tables` is 650 MB). Gerolamino uses its own 64-bit SHA-256 (`src/node/sha256.ts`).
7. **`@harmoniclabs/plutus-machine` 2.1.3, published tarball drift.** npm gives two different contents under the
   same version; the older one silently spends 1.27 M more cpu on the BLS fixture and errors on protocol-11
   `case`/dropList scripts. Gerolamino vendors Gerolamo's installed `2.1.3` (plus the same `cbor`/`plutus-data`/
   `cardano-costmodels-ts` overrides) and `test/phase2Parity.test.ts` pins exact budgets.

## Roadmap

1. **Speed.** Use `@harmoniclabs/crypto`'s fast ed25519 port, and rebuild the VRF on the same curve code.
2. **N2N over WebSocket as a CIP.** Write it from the server and client experience gathered here, so any node
   can serve Gerolamino peers; see `WEBSOCKET_BEARER.md`.
3. **Several peers and chain selection.** Done 2026-10-23 (see "Not being fooled by peers").
4. **Volatile store.** Done 2026-10-28 (see "Volatile store"): blocks within k slots of the tip stay in
   `volatile` files, promoted to immutable chunks as they age; rollbacks inside k touch volatile only.
5. **Ledger state in OPFS.** P0 done 2026-10-29 (see "Local UTxO ledger"): UTxO projection from verified
   blocks, per-block diff log with digest chain, coverage-first local answers, resume/rollback, stale
   detection. P1 snapshot work done 2026-10-30 for local files: streaming MemPack `tables` decoder, signed
   ancillary manifest check, UTxO-only `snapshot.json` base, optional compaction, the extension local-file/peer import UI and the aggregator archive fallback. P2 counters and P3 CEK/cost-model parity done 2026-11-02: real preview fees/deposits/governance replay plus snapshot round-trip, and nine real preview phase-2 fixtures match the ledger's exact units; full epoch/stake-rule and epoch-reward parity remains. The `tables` file is already a sorted run (preview,
   2026-10-22: 3 169 305 entries, 34-byte keys in strictly ascending byte order, 650 MB), so it can serve
   unchanged as a base level with a sparse key index and small sorted delta runs.
   Caveats: those files are signed only by IOG's ancillary Ed25519 key, not the Mithril multi-signature, and
   their values are MemPack, which needs a decoder of our own. Spec: `docs/LEDGER_SPEC.md` (P0 + local P1 import).
6. **Library fixes upstream.** The issues above, on `conformance-fixes`-style branches.
