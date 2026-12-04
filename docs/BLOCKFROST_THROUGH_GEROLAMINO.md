# Blockfrost through Gerolamino (in the browser)

Gerolamino is the browser-side Blockfrost gateway: a page does not call `window.fetch` against a Blockfrost
proxy; it asks the extension, which answers from its own verified store first and otherwise forwards the
request to the Gerolamo peer it is connected to (N2N-over-WebSocket light query, request 8, mini-Blockfrost
backend). If the main relay cannot answer, an extra Gerolamo peer that supports Blockfrost queries answers
instead (the answer's `peer` names it, per-peer announced rate limits honoured). No project_id, no CORS, no
API key; the chain comes over the same socket the node already follows.

## Direct to a Gerolamo node (outside the extension)

When a page or an agent talks to Gerolamo over HTTPS instead of through the extension, use the public
preprod base and a format-valid placeholder project id:

```ts
const base = "https://n2n.onchainapps.io/preprod/api/v0"; // must include /api/v0
const projectId = "preprod" + "a".repeat(33);             // any format-valid id; Gerolamo has no key auth
```

- **Capability**: in the adapter, `provider.capability()` and `provider.schema()` query the relay's `/` and
  `/schema`. Directly: `GET {base}/` returns `network`, `profile`, `tip`, `features`, `endpoints.served_paths`;
  `GET {base}/schema` returns compact per-endpoint response shapes for the selected profile.
- **Profiles**: `tiny`/`light` mask history endpoints (address transactions, asset history, metadata,
  rewards). Masked calls answer **400** with `message` naming the missing feature; branch on
  `body.status_code === 400` and the message, not on 404.
- **Rate limits**: 50 req/s per IP at the edge (burst 100); `POST /tx/submit` has its own 5 req/s bucket.
  A **429** means back off; the body is Blockfrost-shaped.
- **Payment credentials**: `GET {base}/addresses/credential/{56-hex}/utxos` queries by credential, not full
  address (type-agnostic for key/script; bech32 `addr_vkh1…`/`script1…` fixes the type).
- **Two WebSockets, do not mix**: `wss://n2n.onchainapps.io/ws-n2n` is N2N (this extension);
  `wss://n2n.onchainapps.io/preprod/ws` is Gerolamo's JSON Blockfrost stream (`tip`/`block`/`mempool`).

## What a page gets

`window.cardano.gerolamino.enable()` (one approval per site origin) returns an api with:

- `query(path)` → `{ status, body, source: "local" | "relay", peer, proof, ledger }` for any Blockfrost GET
  path (`/blocks/latest`, `/epochs/latest`, `/addresses/{addr}/utxos?count=100&page=1`,
  `/txs/{hash}/utxos`, `/utxo/{txhash:index}`, `/txs/{hash}/metadata`, `/assets/policy/{policy}`, ...).
  `ledger` is `{ startSlot, kind, tipSlot }` on local UTxO answers.
- `submitTx(txCborHex)` → tx id (a wallet-signed transaction; Gerolamino never signs).
- `getTip()`, `getTrust()`, `getNetworkId()`, `getUtxos(address)`, `getAccount(stake)`, `getProtocolParameters()`.

Limits: 60 calls per 10 s per origin; `query` paths start with `/`, max 1024 chars, no `..`; relayed
transaction answers carry Mithril proofs when the setting is on.

## The provider adapter

`src/dapp/blockfrostProvider.ts` (built to `dist/gerolamino-blockfrost.js`) wraps that api in the shape an
SDK provider expects:

```ts
import { enableGerolamino, gerolaminoProvider, hasGerolamino } from "./gerolamino-blockfrost.js";

if (hasGerolamino()) {
    const api = await enableGerolamino();              // approval window once per site
    const provider = gerolaminoProvider(api);          // hand this to the SDK instead of window.fetch
    const tip = await provider.json("/blocks/latest");
    const utxos = await provider.getAllPages("/addresses/" + addr + "/utxos");  // pages of 100, stops on a short page
    const txid = await provider.submitTx(signedCborHex);
}
```

`gerolaminoFetch(api)` gives a fetch-shaped `(url) => {status, body, source}` for SDKs that call a fetch
function internally; it strips `/api/v0` from full URLs. `provider.get(path, {count, page, order})` is the
paged GET; `provider.json` throws on non-200.

## When to use it

- Browser dApp with Gerolamino installed and connected: use the adapter; reads are local-first (stored block
  facts and local UTxO answers with coverage), then relay-backed, and the page never needs the Gerolamo HTTP
  port. A stale or partial local ledger relays rather than inventing UTxO.
- Bun/backend/CI: use the Gerolamo mini-Blockfrost over HTTP on the node's `--port`
  (`http://127.0.0.1:3037/api/v0/*` for a local node, or `http://<node-host>:<http-port>/api/v0/*`);
  the adapter needs `window`.
- Fallback: if `hasGerolamino()` is false (extension absent), keep the OnchainApps/Blockfrost provider; the
  adapter is additive, not a replacement.

## Proof

`bun test test/blockfrostProvider.test.ts` (4 tests: detection/enable, paged GET + error mapping,
getAllPages, submitTx + fetch shape). Live: `bun scripts/adapter-smoke.ts` (Brave headless, the real extension,
the Gerolamo peer): provider.json("/blocks/latest") local 200 (preview height 4,803,xxx),
get("/epochs/latest") relay 200 (epoch 1464), getAllPages("/addresses/{addr}/utxos") relay 200 (9 UTxOs
across 2 pages), get("/blocks/1000") relay 200. `bun scripts/e2e-chrome.ts --dapp` drives the same api in
Brave (`query("/blocks/latest")` → 200 local, `query("/epochs/latest")` → 200 relay, allow/deny per site).
The ledger P0 e2e (`--start chunk`) additionally proves `query("/txs/{hash}/utxos")` and `query("/utxo/{ref}")`
answer locally with `ledger: { startSlot, kind, tipSlot }` and resume the diff log after the offscreen document
is recreated.
