# Gerolamino privacy policy

Last updated: 2026-12-23

Gerolamino is a Chrome (Manifest V3) extension published by Harmonic Laboratories. It runs a Cardano light
node in the browser: it follows the chain from a peer, verifies blocks, stores the verified chain on your
device and answers queries about it. It has no user accounts and no sign-in.

## What is stored on your device

Gerolamino keeps everything in the browser's own storage for the extension (OPFS and
`chrome.storage.local`). Nothing is uploaded to Harmonic Laboratories.

- **Settings:** network (`preview` or `preprod`), relay URLs, start mode, resource mode and feature toggles.
- **Verified chain data:** immutable chunk files, near-tip block files and the local UTxO ledger.
- **Mithril cache:** certificates and anchor files used for Mithril-certified starts.
- **Site approvals:** the web origins you allowed to call the page API (`window.cardano.gerolamino`), so the
  extension can count and rate-limit their calls.

## Network connections

Gerolamino connects only to endpoints you configured or asked it to use. Those servers see the requests and,
like any web server, your IP address.

- **Relay (WebSocket):** the default is the public preprod relay `wss://n2n.onchainapps.io/ws-n2n`, operated by
  Harmonic Laboratories. It carries N2N protocol messages and Blockfrost-shaped queries. You can change it in
  Settings to any Gerolamo peer, including one on your own machine.
- **Mithril aggregator (HTTPS):** `https://aggregator.release-preprod.api.mithril.network/aggregator` (preprod)
  or `https://aggregator.pre-release-preview.api.mithril.network/aggregator` (preview), used only for a
  Mithril-certified start, certified stake checks and transaction proofs.
- **Snapshot sources (HTTPS, optional):** a peer or aggregator you choose in Settings when you use
  **Fetch from peer** or **Fetch from aggregator** for snapshot import.

The data sent is the public blockchain protocol traffic and public query paths (blocks, transactions,
addresses, epochs). The extension does not read page content, cookies, form fields or browsing history.

## Web pages (dApp API)

On `http://` and `https://` pages Gerolamino exposes `window.cardano.gerolamino`. A page can call it only
after you approve that site in the approval window, and you can revoke any approved site in Settings
("Connected sites"). Pages cannot read or change the extension's settings or stored chain.

## What is not collected

- No analytics, telemetry, crash reporting or advertising.
- No personal information, location, health, financial or authentication data.
- No data is sold or shared with third parties.
- No remotely hosted code: all JavaScript is bundled in the extension package.

## Your choices

- Change the relay and network in Settings.
- Revoke site approvals in Settings ("Connected sites").
- Delete the stored chain, ledger and snapshots per network in the Storage card, or wipe a network.
- Removing the extension removes its local data, as with any Chrome extension.

## Contact

Questions about this policy: open an issue at
<https://github.com/HarmonicLabs/gerolamino/issues> or contact Harmonic Laboratories through that repository.
