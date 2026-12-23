# Store screenshots (1280×800, Chrome Web Store 16:10)

Captured from the real extension on Brave against the public preprod relay by:

```bash
TMPDIR=/tmp bun scripts/e2e-chrome.ts --chrome /usr/bin/brave \
  --relay wss://n2n.onchainapps.io/ws-n2n --network preprod --start chunk \
  --no-build --screenshot "$PWD/store/screenshots/raw"
```

Then copy `store-*.png` from the raw directory to `01-dashboard.png`, `02-settings.png`,
`03-query.png` (the `--screenshot` run also saves full-height `popup.png`, `tab.png`, `panel.png`
and `store-*.png`). Use `TMPDIR=/tmp` (or any short path): Chrome's Unix singleton socket fails
with "Socket path too long" under the long Hermes scratch TMPDIR. Use `--chrome /usr/bin/brave`
(branded Chrome 137+ ignores `--load-extension`; Brave still honours it).

| File | Shows |
|---|---|
| `01-dashboard.png` | Wide tab view: sync progress, epoch, trust, peers, verification stats, storage |
| `02-settings.png` | Settings: relay URL, network, resources, start mode, Mithril, snapshot import |
| `03-query.png` | Query card with a relayed `/epochs/latest` answer, recent blocks |
