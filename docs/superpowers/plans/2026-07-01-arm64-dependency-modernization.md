# Electron Dependency Modernization + Native arm64 Build Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Bring this Electron app's dependency tree from 2022-era versions to current stable majors and produce a working native arm64 (Apple Silicon) build for personal use on an M1 Mac.

**Architecture:** No architectural changes — this is a dependency-version bump plus two small, targeted code fixes (a webPreferences default and a Sass API call) required to keep existing behavior working under the new majors. Tasks are ordered to avoid ever leaving the tree in a known-incompatible combination (e.g. `electron-context-menu` v4 requires Electron ≥30, so Electron is bumped before it).

**Tech Stack:** Electron, electron-builder, Node.js (Electron's bundled runtime, plus the local `node`/`yarn` CLI), Sass (Dart Sass JS API), Yarn/`yarn.lock`.

## Global Constraints

- Personal-use build only — no CI/GitHub Actions changes, no code signing/notarization for distribution to others (per spec Non-goals).
- No app-wide ESM conversion. `main.js`/`preload.js`/utils keep `require()` syntax; ESM-only dependencies (`electron-store` v9+, `electron-context-menu` v4+) load via Node's stable `require(esm)` (unflagged since Node 22.12, well within Electron 43's bundled runtime).
- No new test framework — this repo has no automated test suite today, and adding one is out of scope. Verification steps use real, observable commands (`node -e` smoke checks, `yarn start`, packaged-app launch) in place of a formal test runner.
- Target dependency versions (from the spec, verified against the npm registry on 2026-07-01): `electron` 43.x, `electron-builder` 26.x, `electron-store` 11.x, `electron-context-menu` 4.1.2, `auto-launch` 5.0.6, `sass` 1.101.x.

---

## Task 1: Migrate Sass legacy render API and bump `sass`

**Files:**
- Modify: `package.json` (`dependencies.sass`)
- Modify: `src/utils/cssInjector.js:39`

**Interfaces:**
- Consumes: nothing from other tasks.
- Produces: `Injector.injectTheme(theme)` keeps its existing external behavior — still calls `this.win.webContents.insertCSS(styles)` with a CSS string, `styles` still has `;` replaced with ` !important;`. No other task depends on internals of this file beyond that existing contract.

- [ ] **Step 1: Observe today's behavior on the current sass version (baseline)**

Run:
```bash
node -e "
const Injector = require('./src/utils/cssInjector');
const fakeApp = { getAppPath: () => process.cwd() };
const fakeWin = { webContents: { insertCSS: (css) => { console.log('CSS length:', css.length); console.log('Contains !important:', css.includes('!important')); return Promise.resolve('key1'); } } };
const injector = new Injector(fakeApp, fakeWin);
injector.injectTheme('dracula');
"
```
Expected: prints `CSS length: <some number>` and `Contains !important: true`, with no errors (this is the pre-change baseline — `sass.renderSync` still works on the currently-installed old `sass`).

- [ ] **Step 2: Bump `sass` and observe the deprecation warning**

Edit `package.json`:
```json
    "sass": "^1.101.0",
```
(replacing the existing `"sass": "^1.32.8",` line under `dependencies`)

Run:
```bash
yarn install
node -e "
const Injector = require('./src/utils/cssInjector');
const fakeApp = { getAppPath: () => process.cwd() };
const fakeWin = { webContents: { insertCSS: (css) => { console.log('CSS length:', css.length); return Promise.resolve('key1'); } } };
const injector = new Injector(fakeApp, fakeWin);
injector.injectTheme('dracula');
"
```
Expected: still prints `CSS length: <number>`, but stderr now shows a `Deprecation [legacy-js-api]` warning — confirming `renderSync` is deprecated on the new `sass` version and needs to be replaced.

- [ ] **Step 3: Replace the legacy `renderSync` call with the modern `compileString` API**

In `src/utils/cssInjector.js`, replace line 39:
```js
                const result = sass.renderSync({data});
                const styles = result.css.toString().replace(/;/g, ' !important;');
```
with:
```js
                const result = sass.compileString(data);
                const styles = result.css.replace(/;/g, ' !important;');
```
(`compileString` returns a synchronous `CompileResult` whose `.css` is already a string, so `.toString()` is no longer needed.)

- [ ] **Step 4: Re-run the smoke check and confirm the warning is gone**

Run:
```bash
node -e "
const Injector = require('./src/utils/cssInjector');
const fakeApp = { getAppPath: () => process.cwd() };
const fakeWin = { webContents: { insertCSS: (css) => { console.log('CSS length:', css.length); console.log('Contains !important:', css.includes('!important')); return Promise.resolve('key1'); } } };
const injector = new Injector(fakeApp, fakeWin);
injector.injectTheme('dracula');
"
```
Expected: prints `CSS length: <number>` (same order of magnitude as Step 1/2) and `Contains !important: true`, with **no** deprecation warning on stderr.

- [ ] **Step 5: Commit**

```bash
git add package.json yarn.lock src/utils/cssInjector.js
git commit -m "Bump sass to 1.101 and migrate off the legacy renderSync API"
```

---

## Task 2: Bump Electron core (electron, electron-builder, auto-launch) and fix the sandbox default

**Files:**
- Modify: `package.json` (`devDependencies.electron`, `devDependencies.electron-builder`, `dependencies.auto-launch`)
- Modify: `src/main.js:97-102` (main window `webPreferences`)
- Modify: `src/main.js:422-424` (settings window `webPreferences`)

**Interfaces:**
- Consumes: nothing from Task 1.
- Produces: an app that runs under Electron 43 with `nodeIntegration`/`contextIsolation` behavior unchanged from before the bump. Task 3 depends on this task's Electron version already being ≥30 before bumping `electron-context-menu`.

- [ ] **Step 1: Bump `electron`, `electron-builder`, and `auto-launch`**

Edit `package.json`:
```json
  "dependencies": {
    "auto-launch": "^5.0.6",
    "electron-context-menu": "^3.1.1",
    "electron-store": "^8.0.0",
    "sass": "^1.101.0"
  },
  "devDependencies": {
    "electron": "^43.0.0",
    "electron-builder": "^26.0.0"
  }
```
(leave `electron-context-menu` and `electron-store` at their current versions for now — they're bumped in Task 3, after Electron itself is current)

Run:
```bash
yarn install
```
Expected: install completes without error; `node_modules/electron` downloads the arm64 Electron 43 binary (Electron postinstall auto-detects host arch on Apple Silicon).

- [ ] **Step 2: Try to launch the app and confirm the sandbox regression**

Run:
```bash
yarn start
```
Expected: the app window opens, but Google Voice fails to load correctly or the preload script errors (Electron 20+ defaults `sandbox: true` for all renderers, which overrides `nodeIntegration: true` when no explicit `sandbox: false` is set — this is the exact break the spec identified). Check the terminal/devtools console for a `require is not defined` or similar preload error. Quit the app (Cmd+Q or the app menu) after confirming.

- [ ] **Step 3: Add `sandbox: false` to the main window's webPreferences**

In `src/main.js`, replace:
```js
        webPreferences: {
            spellcheck: true,
            preload: path.join(__dirname, 'preload.js'),
            nodeIntegration: true,
            contextIsolation: false
        }
```
with:
```js
        webPreferences: {
            spellcheck: true,
            preload: path.join(__dirname, 'preload.js'),
            nodeIntegration: true,
            contextIsolation: false,
            sandbox: false
        }
```

- [ ] **Step 4: Add `sandbox: false` to the settings window's webPreferences**

In `src/main.js`, replace:
```js
            webPreferences: {
                nodeIntegration: true,
                contextIsolation: false
            }});
```
with:
```js
            webPreferences: {
                nodeIntegration: true,
                contextIsolation: false,
                sandbox: false
            }});
```

- [ ] **Step 5: Re-launch and confirm the fix**

Run:
```bash
yarn start
```
Expected: the app window opens and Google Voice loads normally (same as before the Electron bump). Open the Settings window (tray icon or app menu → Settings) and confirm it opens without errors and its controls (theme dropdown, etc.) are interactive. Quit the app.

- [ ] **Step 6: Commit**

```bash
git add package.json yarn.lock src/main.js
git commit -m "Bump electron to 43 and electron-builder to 26, fix sandbox default regression"
```

---

## Task 3: Bump ESM-only dependencies (electron-context-menu, electron-store)

**Files:**
- Modify: `package.json` (`dependencies.electron-context-menu`, `dependencies.electron-store`)

**Interfaces:**
- Consumes: Electron ≥30 from Task 2 (required by `electron-context-menu` v4).
- Produces: nothing new consumed by later tasks — Task 4 just packages whatever is currently in `package.json`.

- [ ] **Step 1: Confirm both packages load via `require(esm)` under the local Node runtime, before touching Electron**

Run:
```bash
node -e "console.log('electron-context-menu:', typeof require('electron-context-menu'))"
node -e "console.log('electron-store:', typeof require('electron-store'))"
```
(these will still resolve today's old CJS versions — this step is just confirming your local `node` binary is new enough to support `require(esm)` before you rely on it for the ESM-only versions)
Expected: both print a type (`function` or `object`), no `ERR_REQUIRE_ESM`.

- [ ] **Step 2: Bump both packages**

Edit `package.json`:
```json
  "dependencies": {
    "auto-launch": "^5.0.6",
    "electron-context-menu": "^4.1.2",
    "electron-store": "^11.0.2",
    "sass": "^1.101.0"
  },
```

Run:
```bash
yarn install
```
Expected: install completes without error.

- [ ] **Step 3: Verify both now-ESM packages still `require()` cleanly**

Run:
```bash
node -e "console.log('electron-context-menu:', typeof require('electron-context-menu'))"
node -e "console.log('electron-store:', typeof require('electron-store'))"
```
Expected: both still print a type with no `ERR_REQUIRE_ESM` error. If either throws `ERR_REQUIRE_ESM: require() of ES Module ... not supported`, that package uses top-level `await` and can't be loaded via `require(esm)` — stop and pin that one package back to its last CJS-compatible major (`electron-context-menu@^3.1.1` or `electron-store@^8.0.0`) instead of proceeding.

- [ ] **Step 4: Launch the app and confirm both features still work end-to-end**

Run:
```bash
yarn start
```
Expected: app launches. Then manually verify:
- Right-click anywhere in the Google Voice page shows a context menu with "Save Image As…" and "Inspect Element" options (confirms `electron-context-menu` v4 initialized correctly via `contextMenu({...})` in `src/main.js:46`).
- Open Settings, change the theme, close and reopen the app — the theme selection persists (confirms `electron-store` v11 is still reading/writing `store.get('prefs')`/`store.set('prefs', ...)` correctly, per the usages in `src/main.js`).

Quit the app after confirming.

- [ ] **Step 5: Commit**

```bash
git add package.json yarn.lock
git commit -m "Bump electron-context-menu to 4.1.2 and electron-store to 11.0.2"
```

---

## Task 4: Produce and verify the native arm64 build

**Files:**
- None modified — this task packages and manually verifies the app built by Tasks 1–3.

**Interfaces:**
- Consumes: the fully-updated `package.json`/`yarn.lock` and fixed `src/main.js`/`src/utils/cssInjector.js` from Tasks 1–3.
- Produces: a distributable `Voice Desktop.app` (and `.dmg`) under `dist/mac-arm64/` for personal use. Nothing downstream depends on this task.

- [ ] **Step 1: Run the arm64 build**

Run:
```bash
yarn build:arm64
```
Expected: build completes without error and prints a summary showing a `mac-arm64` target. Confirm the output exists:
```bash
ls dist/mac-arm64/
```
Expected: shows `Voice Desktop.app` (and a `.dmg`/`.zip` depending on the configured targets).

- [ ] **Step 2: Launch the packaged app directly**

Run:
```bash
open "dist/mac-arm64/Voice Desktop.app"
```
Expected: the app launches. If macOS instead shows "'Voice Desktop' is damaged and can't be opened" or refuses to launch — this is the known Gatekeeper/arm64 behavior for a build with zero code signature — apply the ad-hoc signing fallback:
```bash
codesign --force --deep --sign - "dist/mac-arm64/Voice Desktop.app"
open "dist/mac-arm64/Voice Desktop.app"
```
Expected after the fallback: the app launches normally.

- [ ] **Step 3: Full manual smoke test**

With the app running, verify each of the following (this is the spec's full smoke-test checklist):
- App window opens and Google Voice loads.
- Start or receive a call; confirm the macOS microphone permission prompt appears the first time, and audio works on the call.
- Trigger a notification (e.g. an incoming message/call) and confirm it displays and is clickable.
- Open Settings → switch themes (including `darkplus`) → confirm the theme visibly changes in the main window.
- Confirm the tray icon is present and its menu (Show/Hide, Settings, Quit) works.
- Confirm the macOS keyboard shortcuts for closing the window (Cmd+W) and quitting (Cmd+Q) both work.

- [ ] **Step 4: Record the result**

If every check in Step 3 passes, the build is verified. No commit is needed for this task (nothing under version control changed) — this is the final acceptance check for the whole plan.

---

## Self-Review Notes

- **Spec coverage:** all six dependency bumps (Task 1: sass; Task 2: electron, electron-builder, auto-launch; Task 3: electron-context-menu, electron-store), both required code fixes (Task 1: `compileString`; Task 2: `sandbox: false` ×2), and the full build/verification checklist (Task 4) are each covered by a task.
- **Ordering risk avoided:** `electron-context-menu` v4 requires Electron ≥30, so Task 3 (which bumps it) is sequenced after Task 2 (which bumps Electron to 43) — the tree is never left in a combination known to be incompatible.
- **No placeholders:** every step has concrete commands, exact code, and expected output; the one conditional branch (Task 3 Step 3, Task 4 Step 2) states the exact fallback action rather than "handle it appropriately."
