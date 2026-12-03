# @swcmb/dsh-ui-adapter

**A DSH UI integration for [dsh-context](https://github.com/bowenliang123/dsh-context) and [billion-context](https://github.com/ranxianglei/billion-context).**

This package connects billion-context's session ledger to DSH's context-usage UI, adds an in-context ledger switch, and applies a small set of UI consistency fixes for commonly used DSH plugins.

- **Package:** `@swcmb/dsh-ui-adapter`
- **Runtime:** DeepSeek Harness (DSH), Node.js `>=22.19.0`
- **License:** GPL-3.0-or-later

[Features](#features) · [Requirements](#requirements) · [Installation](#installation) · [Configuration](#configuration) · [Troubleshooting](#troubleshooting) · [Development](#development)

## Current scope

The active runtime consists of **Context Adapter** only.

The former Session Panel, CS Panel Hider, and Default Sidebar Tab modules are retained in the repository as historical implementation and test material, but they are filtered out of the client bundle and are not applied by the Host entry. Installing this package does not register a DSH session-details sidebar, hide the dsh-claude-style details panel through the former standalone hider, or replace the native guide tab with a custom sidebar tab.

Some UI adjustments related to dsh-claude-style remain part of the active Context Adapter; those are documented below.

## Features

### 1. billion-context ledger in dsh-context

When dsh-context and billion-context are installed and running, the adapter connects the two plugins.

- **One context entry:** dsh-context remains the context panel. A setup script can disable billion-context's duplicate context tab by setting its supported `dsh.contextTab` option to `false`.
- **Ledger switch in the context panel:** the adapter hides dsh-context's recommendation/sponsor card and mounts a compact **压缩账本** switch in that card's place. The switch belongs to the dsh-context overview slot; it is not a floating button and is hidden when that slot is unavailable.
- **Ledger overview:** the card shows the current ledger connection state, billed token total, cache-read amount and hit rate, session count, model, and whether the current DSH session was matched exactly or by fallback.
- **Full ledger view:** selecting the card opens billion-context's normal Web UI in an in-page overlay. It opens the matching session when one is available and follows the DSH light/dark theme.
- **Live refresh:** ledger data is polled every 5 seconds by default. The polling interval is configurable.
- **Session matching:** matching tries normalized exact IDs, then loose ID matching, then the newest available ledger as a fallback. The UI distinguishes an unavailable ledger from a connected ledger that has no record for the current session.

The adapter replaces only the sponsor-card slot. The rest of dsh-context's panel, including its own statistics and event list, remains owned by dsh-context.

### 2. Token-usage projection

The adapter maps billion-context's session ledger into the DSH session projection consumed by dsh-context's token-usage card.

| DSH projection field | Mapping |
|---|---|
| `uncachedInputTokens` | `max(inputTokens - cachedTokens, 0)` |
| `cacheReadTokens` | `min(cachedTokens, inputTokens)` |
| `cacheWriteTokens` | `0` |
| `outputTokens` | billion-context `outputTokens` |

billion-context does not expose a cache-write token count in the session ledger, so the adapter reports zero for that field. The input total remains lossless: uncached input plus cache-read input equals the ledger's billed input total.

The projection patch is enabled by default. It writes to the current session's DSH `tokenUsage` projection with a sequence greater than the existing value, allowing the billion-context ledger to become the data source for dsh-context's usage card. Set `patchUsage: false` to disable this takeover while keeping the ledger card available.

### 3. Same-origin ledger proxy

billion-context's local session endpoint does not provide the browser CORS headers required by a DSH page. The Host half therefore registers read-only routes on DSH's own Web server, and the Client half reads the ledger through those same-origin routes.

| Route | Method | Purpose |
|---|---|---|
| `/__ctx-bili/sessions` | GET | Read billion-context session ledgers |
| `/__ctx-bili/status` | GET | Report the resolved proxy origin and route hit counters |
| `/__ctx-bili/diag` | POST | Send rate-limited renderer diagnostics to the Host log |

The adapter discovers the running billion-context origin from its published runtime information and the `proxy-origin` state file. The default state-file location is `~/.local/state/billion-context/proxy-origin`; when `XDG_STATE_HOME` is set, it uses `$XDG_STATE_HOME/billion-context/proxy-origin`. The configured `origin` is a fallback.

The proxy is read-only with respect to billion-context. It does not edit billion-context's package, database, ledger, or configuration.

### 4. DSH UI consistency adjustments

The active Client Adapter also applies these targeted presentation adjustments:

| Target | Active behavior |
|---|---|
| dsh-context | Hide the recommendation card even when the ledger switch cannot mount |
| dsh-btw | Hide its bottom/global entry buttons and input-area chip |
| dsh-claude-style | Remove transcript and composer fade bands |
| dsh-claude-style | Keep its session-details pane at a 290 px width |
| dsh-claude-style | Restore DSH's native conversation-tab position and appearance; remove the takeover markers and CSS variables used to pin/restyle those tabs |
| dsh-claude-style | Persist the details panel as closed on page load and close it once when it is already open; users can still open it manually |
| DSH header | Add spacing between the model selector and context-usage indicator |

The tab restoration uses a MutationObserver because dsh-claude-style can reapply its view-tab markers after resize, focus, or rerender. The adapter removes those markers again so DSH's native tab styling remains in control.

These are selector-based presentation patches. They do not replace the target plugins' components or change their underlying state.

## Requirements

### Required

- **DeepSeek Harness (DSH)** with the Host Cordis plugin API and Client Module Loader.
- **Node.js 22.19.0 or newer** for the package's Host runtime and scripts.
- **dsh-context** — supplies the context panel, sponsor-card slot, and token-usage projection consumed by the adapter.
- **billion-context** — supplies the running compression proxy, session ledger, and Web UI.

For the ledger card and token projection to work, billion-context must be running and have a session ledger. A newly created session may not appear in the ledger until it has made a request. The current upstream dsh-context package declares Node.js 22.19+ and a DSH compatibility range in its package manifest; check that manifest when pinning an older DSH build.

### Optional integrations

- **dsh-claude-style** — enables the related fade, details-pane, and view-tab adjustments.
- **dsh-btw** — enables the related entry-button and input-chip hiding rules.

The optional UI patches are harmless when their target elements are absent. dsh-claude-style can be installed into the same profile with `dsh plugin --profile <profile> add dsh-claude-style@latest`; its current package manifest declares DSH `>=0.2.2-rc.3`.

### Package dependencies

The package declares no third-party npm runtime dependencies. DSH provides the Cordis services and browser-side React/runtime APIs used by the plugin.

The Host half requires DSH's `webServer` service. The Client half uses DSH's `slots`, `locale`, and session services.

## Installation

Choose the profile that actually runs the DSH UI you want to modify. DSH plugin bundles are profile-scoped.

### A. Install from the package registry

For a regular CLI-managed profile, install the required packages into the same profile. If dsh-context and billion-context are already installed, add only the adapter:

~~~bash
dsh plugin --profile <profile> add @swcmb/dsh-ui-adapter@latest
~~~

To install all three packages together:

~~~bash
dsh plugin --profile <profile> add dsh-context@latest billion-context@latest @swcmb/dsh-ui-adapter@latest
~~~

For example:

~~~bash
dsh plugin --profile web add dsh-context@latest billion-context@latest @swcmb/dsh-ui-adapter@latest
~~~

The command forwards the package operation to pnpm. Make sure pnpm is available on PATH. After installation, inspect the composed profile and start or restart it:

~~~bash
dsh --profile web --dump-config
dsh --profile web
~~~

Replace `web` with your actual profile name. Bundle membership is loaded at profile startup, so restart an already-running profile after adding the package.

### B. Install a local checkout into a CLI-managed profile

Run from the repository directory:

~~~bash
git clone https://github.com/Swcmb/dsh-ui-adapter.git
cd dsh-ui-adapter
dsh plugin --profile <profile> add .
~~~

DSH links the local checkout into that profile and reconciles its bundle manifest. Restart the profile after installation.

### C. Install into the Electron-managed Desktop profile

The Electron Desktop installation owns its `desktop` profile. The standalone npm DSH CLI does not manage that reserved profile. If dsh-context or billion-context is missing, install those dependencies through the Desktop installation's bundled CLI or its plugin manager. The bundled CLI is typically at `<DSH_INSTALL>/resources/runtime/cli/bin/dsh.cmd`:

~~~powershell
& "<DSH_INSTALL>/resources/runtime/cli/bin/dsh.cmd" plugin --profile desktop add dsh-context@latest billion-context@latest
~~~

For the adapter checkout itself, use the installer shipped in this repository.

First clone the repository, then preview the exact profile changes:

~~~powershell
git clone https://github.com/Swcmb/dsh-ui-adapter.git
cd dsh-ui-adapter

node scripts/install.mjs --profile "<DSH_HOME>\profiles\desktop" --dry-run
~~~

After checking the reported target path, apply the installation:

~~~powershell
node scripts/install.mjs --profile "<DSH_HOME>\profiles\desktop"
~~~

The script creates a package junction pointing to the checkout, adds the local package dependency, and registers the bundle in the profile manifest. It backs up the profile's package manifest before changing it. It does not modify other plugins.

To remove the local registration with the same installer:

~~~powershell
node scripts/install.mjs --profile "<DSH_HOME>\profiles\desktop" --undo
~~~

Review the script output and profile backup before using the undo operation.

### D. Disable billion-context's duplicate context tab

After installing the adapter, run its setup script. It changes only the supported `dsh.contextTab` key in billion-context's configuration. For the commands below, run them from the installed profile directory; otherwise use the absolute path to the installed script.

Preview first:

~~~bash
node node_modules/@swcmb/dsh-ui-adapter/scripts/setup.mjs --dry-run
~~~

Apply:

~~~bash
node node_modules/@swcmb/dsh-ui-adapter/scripts/setup.mjs
~~~

The default configuration path is `~/.config/billion-context/billion-context.json`. The script creates a backup before the first write. To use a different path, set `BILI_CONFIG_FILE`:

~~~powershell
$env:BILI_CONFIG_FILE = "D:\path\to\billion-context.json"
node node_modules/@swcmb/dsh-ui-adapter/scripts/setup.mjs --dry-run
node node_modules/@swcmb/dsh-ui-adapter/scripts/setup.mjs
~~~

To restore the saved configuration:

~~~bash
node node_modules/@swcmb/dsh-ui-adapter/scripts/setup.mjs --undo
~~~

This option only removes billion-context's duplicate context tab. It does not disable compression, the billion-context Web UI, the ledger, settings, or the `/acp` command.

After installation and setup, restart DSH so the Host route and Client bundle are both loaded.

## Configuration

The following values are read from the plugin's DSH configuration object. Defaults are applied when a value is missing or invalid.

| Key | Default | Description |
|---|---:|---|
| `origin` | `http://127.0.0.1:18787` | Fallback billion-context proxy origin. Runtime origin discovery takes precedence. |
| `pollMs` | `5000` | Ledger polling interval in milliseconds. Values below 1000 use the default. |
| `patchUsage` | `true` | Write billion-context usage into DSH's `tokenUsage` projection. |
| `switchLabel` | `压缩账本` | Label displayed on the ledger switch and overlay. |
| `lang` | `zh` | Reserved compatibility field. The active renderer currently does not read it, so changing it has no visible effect. |

Example profile patch:

~~~yaml
- id: dsh-ui-adapter
  config:
    origin: http://127.0.0.1:18787
    pollMs: 5000
    patchUsage: true
    switchLabel: 压缩账本
~~~

Place this override in the profile's `cordis.patch.yml` after the package is installed. Keep the bundle's inserted row and override its `config`; do not add a second bundle registration.

## Runtime behavior and boundaries

- The ledger switch is displayed only in the dsh-context recommendation-card slot. There is no floating fallback button.
- The adapter does not start billion-context. Its proxy and Web UI must already be running.
- The Host proxy reads the billion-context ledger. It does not write to billion-context.
- Token-usage projection writes can be disabled with `patchUsage: false`.
- When there is no matching current-session ledger, the card reports the connection and matching state instead of treating an empty ledger as a network failure.
- The three historical sidebar modules are not loaded. Their source files and tests remain in this repository but are not part of the active runtime bundle.

## Troubleshooting

### The ledger card does not appear

1. Open dsh-context's overview where its recommendation-card slot is rendered.
2. Confirm dsh-context is installed and active.
3. Confirm the current version still renders the `a.lc-recom` slot targeted by this adapter.
4. Confirm the adapter Client bundle has loaded and restart DSH after bundle installation.

The switch intentionally stays hidden when the target slot does not exist.

### The card says billion-context is unavailable

1. Confirm the billion-context proxy is running.
2. Confirm its `proxy-origin` file or configured fallback origin points to the active instance.
3. Check the DSH Host log for route registration and request failures.
4. A 404 on `/__ctx-bili/sessions` usually means the Host route has not been registered by the running DSH process yet; restart DSH. The client also has a fallback to billion-context's `/__bili/sessions` relay when that route is missing and the upstream relay is enabled.

Useful route checks from the DSH page origin:

~~~text
GET /__ctx-bili/status
GET /__ctx-bili/sessions
~~~

### The ledger is connected but usage is not updated

The current conversation needs a matching session in billion-context, and the DSH `sessions` service must be available to the Client module. Check whether `patchUsage` is enabled. The adapter reports projection failures separately from ledger connection failures.

### Logs and diagnostics

The Host half writes `.host.log` in the installed plugin directory. It records Host entry, route registration, route hits, and rate-limited Client diagnostics. The renderer console and DSH page diagnostics can help distinguish a missing Client module from a missing ledger record.

## Development

Clone the repository and install the package into a test profile using the procedure above.

~~~bash
npm test
~~~

The test suite covers ledger mapping, session matching, proxy routing, token calculations, Client behavior, CSS/DOM integration contracts, configuration parsing, and the historical module contracts.

For a read-only check against an installed profile:

~~~bash
node scripts/verify.mjs --profile <profile-directory>
~~~

The verifier checks bundle registration, package resolution, Host route registration, and Client bundle behavior. It does not replace a live DSH renderer check.

### Relevant source files

| Path | Purpose |
|---|---|
| `lib/index.js` | Active Cordis Host entry |
| `lib/host-adapter.mjs` | Config injection and Host route registration |
| `lib/proxy.mjs` | Read-only same-origin proxy for billion-context |
| `lib/ledger.mjs` | Ledger mapping, session matching, and token calculations |
| `lib/client.js` | Active single-module Client bundle; disabled historical descriptors are filtered here |
| `lib/client-adapter.js` | Active ledger switch, polling, usage projection, and UI patches |
| `scripts/install.mjs` | Installer for an Electron-managed/local profile |
| `scripts/setup.mjs` | Explicit billion-context duplicate-tab setup/undo |
| `scripts/verify.mjs` | Read-only installed-profile verification |
| `tests/` | Automated tests |

## Related projects and license

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) — DSH runtime and plugin APIs.
- [dsh-context](https://github.com/bowenliang123/dsh-context) — context panel and token-usage UI.
- [billion-context](https://github.com/ranxianglei/billion-context) — compression proxy, ledger, and Web UI.
- [dsh-claude-style](https://github.com/Nwflower/dsh-claude-style) — optional UI integration target.
- dsh-btw — optional integration; its entry buttons and input chip are hidden when the matching elements are present.

The project is licensed under [GPL-3.0-or-later](COPYING). Portions adapted from dsh-claude-style retain their original MIT notices; see [NOTICES.md](NOTICES.md).
