# signet-bridge

The JavaScript half of the Signet wallets. It bundles octez.js (Trilitech's fork of Taquito),
its Ledger signer, the Octez Connect wallet SDK, a WalletConnect v2 wallet implementation
(`src/walletconnect/`), TzEL shielded transactions (`src/tzel.js`) and Signet's own operation
pipeline into one script, `dist/taquito-bridge.js`. Each host runs it in its own JavaScript engine
and provides the native functions described below:

- **Signet** for macOS (`drchrispinnock/signet`, JavaScriptCore). It carries this repository as
  the submodule `TaquitoBridge/`, and its `CLAUDE.md` describes how the bridge is used.
- **Signet for Windows** (`drchrispinnock/signet-windows`, ClearScript V8).
- **Signet for Linux and FreeBSD** (`drchrispinnock/signet-gtk`, JavaScriptCore through WebKitGTK).

Secret keys enter the bridge only for the one operation they sign. Ledger keys never leave the
device.

## Building and testing

```sh
npm ci
npm run build        # minified, into dist/taquito-bridge.js; `npm run build:dev` keeps a source map
npm test             # offline regressions
```

`dist/taquito-bridge.js` is committed, and the hosts ship it as it is. CI rebuilds it from the
lockfile and fails if it differs, so **rebuild and commit the bundle with every source change**.
The TzEL vector test reads a checkout of `trilitech/tzel` (`TZEL_VECTORS=<file>`, or a `tzel`
clone beside this repository or beside the repository it is a submodule of). Without one it is
skipped. Those vectors are licensed and must never be copied here.

## Branches and versions

- `main` builds on published octez.js. Signet's `main`, and the ports, pin it.
- `vienna` is the experimental line. It uses a vendored octez.js built from an unpublished branch
  with Vienna's stateful accounts, plus our patches in `vendor/octez.js/patches`, and only Signet's
  dev builds (`v0.x.0-dev.*`, from `claude@viennanet-accounts`) pin it. It merges back into `main`,
  without `vendor/`, once octez.js publishes those features.

`version()` returns the bridge's version, and a release is tagged `v<version>` on `main`. CI checks
that the tag, `version()` and `package.json` agree. Raise the version whenever the export surface
or the host contract changes.

## The host contract

Before evaluating the bundle, the host installs a global `__signet` object and a `console`. All
messages and replies cross the boundary as JSON strings. Hosts call exports as
`TaquitoBridge.<name>(...args)` and await the returned promise.

**Calls the host must never time out.** `signingCalls()` lists the exports that sign, inject or
hold a Ledger session (`src/signing-calls.json`). A host must give these no deadline and never
cancel them, because a lost outcome there can pay twice. Every other export is a read the host may
time out, after which it discards the context. Each host keeps its own copy of the list and
compares it with `signingCalls()` in its tests. `test/signing-exports.cjs` checks the list against
the code by following every export that reaches a signer.

**Native functions on `__signet`:**

| Area | Functions | Completion callback (a global the host calls) |
|---|---|---|
| Timers | `setTimer(id, ms)`, `clearTimer(id)` | `__signet_timerFired(id)` |
| Randomness | `randomBytes(n)` returns the bytes, synchronously | none |
| HTTP | `fetch(id, url, method, headersJSON, body)`, `cancelFetch(id)` | `__signet_fetchDone(id, status, statusText, headersJSON, bodyText, error)` |
| WebSockets (WalletConnect relay only) | `websocketOpen(id, url)`, `websocketSend(id, text)`, `websocketClose(id)` | `__signet_websocketEvent(id, kind, data)` |
| Ledger (USB HID) | `ledgerDevices()`, `ledgerSessionBegin(id, device)`, `ledgerSessionEnd(id)`, `ledgerExchange(id, device, apduHex, timeoutMs)` | `__signet_ledgerSessionReady(id, error)`, `__signet_ledgerDone(id, responseHex, error)` |
| AirGap Vault | `airgapSign(id, requestJSON)` | `__signet_airgapDone(id, signatureHex, error)` |
| Remote signers | `remoteSign(id, requestJSON)` | `__signet_remoteDone(id, replyJSON, error)` |
| Key-value storage (Octez Connect, WalletConnect) | `storageGet(key)`, `storageSet(key, value)`, `storageDelete(key)` | none |
| Events | `octezConnectEvent(json)`, `walletConnectEvent(json)` | none |
| Unknown-outcome journal (optional; in memory without it) | `operationRead()`, `operationSave(json)` and `operationRemove(hash)`, each returning an error string or nothing | none |

The functions a feature needs are only called when that feature is used, so a host may leave out
whole areas it does not offer (Ledger, AirGap, remote signers). Using such a feature then fails
with an error, except for WebSockets, where a missing `websocketOpen` reads as a refused
connection. The macOS host's `Signet/Services/TaquitoBridge.swift` is the reference
implementation. It also has the budgets a host should enforce on replies (sizes, JSON depth) and
the log redaction rules.

`src/polyfills.js` builds timers, `fetch`, `TextEncoder`, `crypto.getRandomValues`, `Buffer` and
`WebSocket` on top of these functions. It also turns off octez.js's own HTTP retry
(`OCTEZJS_HTTP_RETRY_COUNT = "0"`), because a retried injection would hide a lost reply that the
host must judge itself.

## Licence

MIT (`LICENSE.md`). The bundle includes third-party packages under their own licences, whose
notices esbuild keeps in the bundle.
