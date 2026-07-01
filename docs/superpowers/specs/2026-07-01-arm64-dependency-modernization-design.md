# Electron dependency modernization + native arm64 Mac build

## Context

This fork hasn't been updated since 2022-08-04 (Electron 14, electron-builder 23). The maintainer's Mac is Apple Silicon (arm64) and will stop running Intel binaries. An arm64 build script (`build:arm64`) already exists in `package.json` from a 2022 PR, but the dependency tree is ~4 years stale.

## Goal

Produce a working native arm64 build of this app for personal use on the maintainer's M1 Mac, with the full dependency tree brought up to current supported majors. Out of scope: CI/CD pipeline changes, code signing/notarization for distribution to others, publishing releases.

## Approach

Jump directly to latest stable majors for every dependency rather than stepping through intermediate versions — this app's Electron API surface is small (single `BrowserWindow` loading a URL, no `remote` module, no `BrowserView` usage despite the stale import), so the blast radius of breaking changes is limited and each was individually verified below.

## Dependency changes

| Package | From | To | Notes |
|---|---|---|---|
| `electron` | 14.2.4 | 43.x | Native arm64 support; current security baseline |
| `electron-builder` | 23.0.2 | 26.x | Required to build against modern Electron |
| `electron-store` | 8.0.0 | 11.x | ESM-only since v9 — handled via Node's `require(esm)`, no conversion needed |
| `electron-context-menu` | 3.1.1 | 4.1.2 | Also ESM-only since v4 — same handling |
| `auto-launch` | 5.0.5 | 5.0.6 | Trivial patch bump, no breaking changes |
| `sass` | 1.32.8 | 1.101.x | Legacy JS render API removed upstream, requires one call-site migration |

### Why no ESM conversion is needed

`electron-store` v9+ and `electron-context-menu` v4+ dropped CommonJS exports and are ESM-only. Rather than converting `main.js`/`preload.js`/utils to ES modules (touching every file's import style for a small win), we rely on Node's `require(esm)` — synchronous `require()` of an ES module from CommonJS — which went stable and unflagged as of Node 22.12 and is bundled well within Electron 43's runtime. `main.js` keeps its existing `require('electron-store')` / `require('electron-context-menu')` calls unchanged.

Risk: `require(esm)` cannot load a module that uses top-level `await`. Neither package does today (verified: both are simple synchronous utility wrappers), but this is the one thing to watch if either package's `require()` call throws after the bump — the fallback would be pinning that one package to its last CJS-compatible major.

## Required code changes

1. **`src/main.js`** (webPreferences blocks, ~line 100 and ~line 423): add `sandbox: false`. Electron defaulted `sandbox: true` for all renderers since v20. This app relies on `nodeIntegration: true` + `contextIsolation: false` so the loaded Google Voice page and preload script can use Node/`require`; without an explicit `sandbox: false`, the new default silently disables that.
2. **`src/utils/cssInjector.js`** (line 39): replace `sass.renderSync({data})` with `sass.compileString(data)` — the legacy render API is being removed upstream; the modern `compileString` API is synchronous and returns `.css` the same way.
3. **`package.json`**: bump the six dependencies above. No changes needed to `build:arm64`/`build.mac` config — the arch flags and mac build target were already wired up in the 2022 arm64-support commit.

## Build & verification plan

There's no automated test suite in this repo, so verification is a manual smoke test of the built app:

1. Apply dependency bumps and the two code fixes, `yarn install`.
2. `yarn build:arm64`, confirm output targets `mac-arm64`.
3. Launch the built `.app` directly on the M1 Mac (not via a Gatekeeper-quarantined download) and check:
   - App launches and loads Google Voice
   - Mic permission prompt appears and audio works on a call
   - Notifications fire
   - Theme switching (including darkplus, touched in 2022) still applies
   - Tray icon and settings window work
   - macOS close-window/quit keyboard shortcuts (added 2022) still work
4. If macOS refuses to launch the unsigned arm64 build ("app is damaged") — a known Gatekeeper behavior for unsigned arm64 binaries — fall back to ad-hoc codesigning: `codesign --force --deep --sign - "Voice Desktop.app"`, then re-verify launch.

## Non-goals

- No CI/GitHub Actions changes (workflow is already stale/broken but out of scope — personal build only)
- No code signing/notarization setup for distributing to others
- No security hardening of the existing `nodeIntegration`/`contextIsolation: false` setup (pre-existing, unrelated to this upgrade, and changing it risks breaking the app's core mechanism of injecting into the loaded Google Voice page)
