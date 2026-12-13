# Development Status

_Last reviewed: 2026-11-20. Statuses reflect repository inspection and observed CI evidence, not a complete manual QA pass._

Status definitions are authoritative in the root `AGENTS.md`. In particular, `COMPLETED` requires testing and verification.

| System | Status | Description | Known issues / remaining work | Relevant files |
|---|---|---|---|---|
| Browser application shell | FUNCTIONAL | Main browser page, toolbar, side panels, canvas and dialogs exist. | Manual browser/responsive smoke test not performed in this review. | `Website/index.html` |
| Core app orchestration | NEEDS IMPROVEMENT | Main runtime owns world state, material selection, input, simulation scheduling and integrations. | Large orchestration module; continue extracting responsibilities behind stable interfaces. TS/JS pair must stay synchronized. | `Website/js/main.ts`, `Website/js/main.js` |
| Material system | FUNCTIONAL | Material definitions and state buffers integrate with simulation and rendering. Grass (ID 34) is simulation-generated only and is no longer selectable from the Materials palette. | Verify material ID consistency across JS, Rust, offline build and multiplayer payloads after changes; browser palette and growth smoke tests remain pending. | `Website/js/main.ts`, `Website/js/main.js`, `Website/js/life.ts` |
| Life and vegetation | NEEDS IMPROVEMENT | Multiple plant definitions and growth logic exist, with soil and grass material support. Seeds pass through grass, stop at first soil contact (including beside air pockets), and germinate using contacted-soil moisture. | Procedural growth, environmental conditions, spread and seed germination still need browser behavior testing. | `Website/js/life.ts`, `Website/js/main.ts` |
| Particle/grid physics | FUNCTIONAL | Rust exports particle stepping; JS integrates world orchestration and visual interpolation. | Runtime performance and edge cases not manually profiled in this review. | `Website/wasm/src/grid.rs`, `Website/wasm/src/engine.rs`, `Website/js/wasm-engine.ts` |
| Chemistry/reactions | FUNCTIONAL | Rust chemistry module and consolidated WASM step entry point exist. | Verify reaction edge cases and state-array compatibility when changing materials. | `Website/wasm/src/chemistry.rs`, `Website/wasm/src/lib.rs` |
| Pixel rendering | NEEDS IMPROVEMENT | Rust/WASM rendering applies a random shade stored per occupied cell; browser movement code carries the shade with particles during falling and sliding. | WASM build, TypeScript compilation, browser JS syntax validation, offline bundle build, and Pages deployment passed. Manual visual/performance and multiplayer checks remain; clients assign independent local visual shades. | `Website/wasm/src/render.rs`, `Website/js/main.ts`, `Website/wasm/src/grid.rs` |
| Rope and airborne physics | NEEDS IMPROVEMENT | Dedicated JS solver handles rope contacts, rope motion, and airborne particle behavior; Rust rope stepping also exists. | Rope-to-particle interactions and ownership boundaries require careful review; do not duplicate solver behavior. | `Website/js/physics-engine.ts`, `Website/wasm/src/ropes.rs`, `Website/wasm/src/rigid_bodies.rs` |
| Input rasterization | FUNCTIONAL | Rust/WASM maps pointers and paints circular brushes/line segments. | Test all tools, pointer edges, brush radii and canvas sizes after changes. | `Website/wasm/src/input.rs`, `Website/js/main.ts` |
| Multiplayer client/netcode | NEEDS IMPROVEMENT | WebSocket codec, rooms, transport and synchronization are split into modules; snapshots and reliable operations are implemented. | Relay stroke validation accepts built-in material IDs through 35; the default client URL now targets the self-hosted relay on port 3000. Full host/client integration, reconnect, out-of-order update and host migration QA remain unverified. | `Website/js/netcode/`, `Server/server.ts` |
| Self-hosted server | NEEDS IMPROVEMENT | Node.js relay, lobby handling, client-hosted authoritative simulation, launcher and YAML configuration exist. Server updater source is pinned to the existing `main` branch; version bumped to 1.3.6 to force stale 1.3.4 installations to refresh. | Requires user-hosted process/network access; in-memory rooms do not persist; HTTPS requires WSS. Windows auto-update/startup has not yet been tested after the version bump. No public matchmaking backend. | `Server/server.js`, `Server/download-website.js`, `Server/version.json`, `Server/Start Server.bat` |
| WASM build pipeline | FUNCTIONAL | GitHub Actions workflow builds Rust target and publishes `Website/pkg/`. | Confirm latest dedicated build workflow on demand; tracked generated package policy conflicts with README wording. | `.github/workflows/build-wasm.yml`, `Website/wasm/`, `Website/pkg/` |
| Offline edition | FUNCTIONAL | Generator embeds runtime, WASM, font and assets into a standalone HTML file; CI validates generated output. | Manual offline `file://` and no-network browser test not performed in this review. | `Offline/build-offline.mjs`, `Offline/offline.html` |
| GitHub Pages deployment | FUNCTIONAL | Workflow compiles TS, checks browser JS, assembles site and deploys Pages. A recent deployment completed successfully. | Re-run after changes; manual production smoke test not performed here. | `.github/workflows/pages.yml` |
| Agent documentation | COMPLETED | Required seven-file documentation set is being added in this commit. | Keep it current as implementation changes. | `AGENTS.md`, `Agents/` |

## Verification record

- Repository tree and current source files inspected on `main`.
- A recent Pages deployment for commit `1aa8718dc16c03e72949b1562d0ca2f0075c2318` was observed with conclusion `success`.
- An offline build workflow produced the current generated `Offline/offline.html` commit `6e85f1b7152e002fe72167c85703b2ace5a7ca6c`.
- No local Rust, TypeScript, browser, offline, or multiplayer tests were run during this documentation-only change.

Update this table after each meaningful implementation or test. Do not promote a row to `COMPLETED` without verified tests.


## 2026-11-21 icon update

- Manage and TNT SVG assets are wired into the online UI and offline build source.
- Offline generation completed successfully in GitHub Actions. Website TypeScript compilation and browser JavaScript syntax validation also passed. Manual online-browser and offline `file://` visual checks remain unverified.


## 2026-11-21 — Grass palette removal

- Grass was removed from the placeable Materials list; automatic grass growth and its internal material ID remain enabled.
- TypeScript/JavaScript and the static material-count placeholder were updated. Runtime browser/offline verification is pending.


## 2026-12-06 — Particle color variation and UI refinement

- Added deterministic, per-cell color variation in the Rust renderer, avoiding per-frame randomness, allocations, or simulation-state changes.
- Refined the browser shell spacing, panel hierarchy, controls, canvas frame, and purple accent treatment.
- Rust tests were added for stable/bounded variation and neutral empty-cell behavior. Test execution and browser visual verification remain pending.


## 2026-12-06 — Server updater branch recovery

- Confirmed `main` is the repository's only branch and `local-server` does not exist.
- Bumped the server version to 1.3.5 to trigger launcher repair of stale 1.3.4 installations.
- Windows launcher and website-download startup verification remain pending.


## 2026-12-06 — Interpolation erase fix

- The main runtime erase helper now removes particles at their interpolated display position, clears their destination cell and associated state, and invalidates the stale movement entry.
- Updated Website/js/main.ts and Website/js/main.js together. TypeScript/build, browser, offline, and multiplayer verification have not yet been run for this fix.


## 2026-12-06 — Multiplayer material validation

- Fixed the WebSocket relay rejecting built-in material IDs 29–35 in stroke events. The game defines built-in material IDs through 35, so the old upper bound of 28 silently discarded valid player strokes.
- Updated `Server/server.ts` and its paired runtime `Server/server.js`; bumped the server version to 1.3.6 so existing installations refresh.
- Static source validation only; a live two-player multiplayer session and Windows updater run still need host-side verification.


## 2026-12-06 — Multiplayer lobby connection fix

- Fixed the client using the GitHub Pages host and path as its default WebSocket endpoint. It now uses the shared `serverAddress()` helper, which targets `ws(s)://<hostname>:3000/pixelphyx` when no custom server address is saved and preserves an explicitly entered server address.
- Updated `Website/js/netcode/multiplayer.ts` and its paired JavaScript runtime.
- Static source verification passed. GitHub Pages build and actual lobby creation remain pending.


## 2026-12-06 — Shade persistence and multiplayer default address

- Pixel rendering stays NEEDS IMPROVEMENT: shades are deterministic and survive snapshots; visual browser check pending.
- Multiplayer client stays NEEDS IMPROVEMENT: default address fixed for public HTTPS pages; live host/client test pending.


## 2026-12-06 — Enable lobby creation before connecting

- Removed the initial disabled state from the Create server button. Clicking it now uses the existing connection flow and reports a connection error if the local or configured relay is unavailable.
- This removes the requirement to press Connect to server first; a running relay is still required.


### Multiplayer lobby creation
- Status: NEEDS IMPROVEMENT
- The Create server action now uses a document-level capture-phase click handler and logs immediately when invoked.
- Remaining work: verify on the deployed GitHub Pages site with a running relay, including headless simulation startup.
- Relevant files: `Website/index.html`, `Website/js/main.js`, `Website/js/netcode/multiplayer.js`, `Server/server.ts`.


### Multiplayer error reporting
- Status: NEEDS IMPROVEMENT
- Server errors now reject pending room requests and asynchronous errors are displayed instead of being silently lost. Runtime logs are written to the browser console.
- Remaining work: test lobby creation against the user's actual relay and resolve any reported headless browser startup issue.
- Relevant files: `Website/js/main.ts`, `Website/js/main.js`, `Website/js/netcode/multiplayer.ts`, `Website/js/netcode/multiplayer.js`.


## 2026-12-06 — Remove headless-browser lobby dependency

- Lobby creation no longer launches a second hidden browser session. The player creating the room remains the authoritative host, matching the existing client synchronization design.
- This removes browser auto-detection and Playwright startup as a prerequisite for creating a lobby. The relay still requires Node.js 20+ and a reachable WebSocket connection.
- Updated paired `Server/server.ts` and `Server/server.js`; bumped `Server/version.json` to 1.3.7 so existing launchers refresh the server runtime.
- Static source review only. A live lobby, two-client join, host disconnect, and Windows updater test remain necessary.


## 2026-12-06 — Remove unused browser automation dependency

- Removed Playwright from the server's production dependencies and launcher setup because room creation now uses the creator's browser as the authoritative host.
- Bumped the server updater version to 1.3.8 so existing installations refresh the launcher-managed server files and package manifest.
- Runtime multiplayer verification remains pending.


## 2026-12-06 — Relay startup availability

- The relay now opens its configured listener before downloading the local website cache, so a website download failure cannot block WebSocket service startup.
- Added explicit listener error logging and a listening status message; updater version is 1.3.9.
- Static review only. A restart and remote Tailscale connection test are still required.


| Secure Tailscale WebSocket transport | NEEDS IMPROVEMENT | Server startup creates a direct TLS listener with `tailscale cert`; the client uses WSS port 3443 without Tailscale Serve. | Requires enabled tailnet HTTPS certificates, permitted tailnet ACLs, successful certificate issuance, and a real remote browser connection test. | `Server/server.ts`, `Server/server.js`, `Website/js/main.ts`, `Website/js/main.js` |


## 2026-12-06 — Direct secure multiplayer listener

- Multiplayer transport: NEEDS IMPROVEMENT. Added direct WSS on the Tailscale MagicDNS hostname using a certificate generated by `tailscale cert`; no Tailscale Serve proxy is required. Local WS remains available.
- The Windows firewall helper now opens both the local relay and TLS ports. HTTPS/WSS client address parsing defaults to port 3443.
- Static source review only. Certificate issuance, firewall behavior, GitHub Pages deployment, and live two-client lobby/simulation tests remain unverified.


## 2026-12-06 — Interpolation erase follow-up

- Reworked erasing around a shared segment-based path. It removes particles at their interpolated screen position, clears destination cell state, and rebuilds all interpolation lookup structures from surviving cells.
- Local erase pointer samples and multiplayer erase stroke points are connected into continuous segments; this also closes gaps left by sparse pointer events.
- Updated `Website/js/main.ts` and `Website/js/main.js`. TypeScript compilation, Pages deployment, offline regeneration, and browser reproduction testing are pending; keep rendering/core orchestration at NEEDS IMPROVEMENT until visually verified.


## 2026-12-06 — Automatic secure tunnel fallback

- Added automatic LocalTunnel fallback when Tailscale TLS setup fails. The server prints a temporary public WSS URL using port 443.
- Client secure WebSocket URL normalization now uses standard port 443 unless an explicit port is supplied. Direct Tailscale TLS continues to use its explicit port 3443.
- Live tunnel availability, browser handshake, and two-client lobby/simulation tests remain unverified. Multiplayer remains NEEDS IMPROVEMENT until those tests pass.


## 2026-12-06 — Standard server networking restored

- Removed Tailscale TLS and automatic LocalTunnel fallback.
- Removed automatic firewall setup from the launcher and deleted the firewall helper.
- Removed Playwright and LocalTunnel production dependencies; server updater version is 1.4.3.
- Standard HTTP/WebSocket listener remains on port 3000. Runtime and two-device verification are pending.


## 2026-12-07 — Gas/liquid displacement
- Status: FUNCTIONAL. Rust tests and a browser before/after check passed. Reaction edge cases (fire vs water) not retested.

## 2026-12-07 — Multiplayer connection
- Status: NEEDS IMPROVEMENT. Relay protocol verified with a Node two-client test; real two-device test pending.


## 2026-12-08 — GitHub Pages deployment repair

- Removed unresolved Git merge-conflict markers from `Website/js/main.ts` and `Website/js/main.js`, which caused TypeScript compilation to fail before Pages artifact creation.
- Pages deployment status remains NEEDS IMPROVEMENT until the new Actions run completes successfully.


## 2026-12-08 — Server source merge-conflict cleanup

- Removed unresolved merge-conflict markers from `Server/server.ts` and `Server/server.js`. The selected implementation retains protocol-level WebSocket ping/pong heartbeat handling.
- GitHub Pages deployment succeeded in Actions run 48005517791 for commit 403d5f1aae7e1e3eeebefc54861a94dd54bed33a.


## 2026-12-12 — Multiplayer Start/Stop control

- Multiplayer UI now exposes a Start Server / Stop Server toggle tied to the room host state. Starting creates a relay room; stopping leaves it. A joined client cannot start another room until leaving.
- The browser tab remains the authoritative simulation host. This UI does not launch the Node.js relay process; a running reachable relay remains required.
- Status remains NEEDS IMPROVEMENT until a real two-browser host/join/sync/stop test passes.


## 2026-12-13 — Multiplayer connection address correction

- Status remains NEEDS IMPROVEMENT pending live host/client verification.
- Same-origin HTTP hosting now takes priority over stale saved addresses; HTTPS pages continue to use the saved relay address.
- Connection errors expose the attempted endpoint. Files: `Website/js/netcode/multiplayer.ts`, `.js`.


## 2026-12-13 — Multiplayer lobby control cleanup

- Multiplayer remains NEEDS IMPROVEMENT pending live two-client testing.
- Replaced the Start Server / Stop Server toggle with Create Lobby; Leave server is now the only room-exit action.
- The self-hosted WebSocket relay remains required. GitHub Pages cannot host the multiplayer socket itself.
- Static source checks confirm the paired TypeScript/JavaScript files use the same lobby flow; live network verification remains outstanding.


## 2026-12-13 — Server updater 404 repair

- Fixed the repair loop's self-download of `Start Server.bat`, which caused a 404 immediately after README.md was installed.
- Bumped Server/version.json to 1.4.5 to trigger the repair on existing installs.
- Current launcher and README contain no automatic Windows Firewall setup. Server networking still requires users to configure access themselves if Windows blocks inbound traffic.

## 2026-12-13 — Background-tab performance

- Core app orchestration: remains NEEDS IMPROVEMENT; hidden-tab scheduling now suspends RAF, simulation, and rendering, then resumes with clean timing and no background catch-up burst.
- Relevant files: `Website/js/main.ts`, `Website/js/main.js`.
- Verification: GitHub Pages TypeScript compilation, browser JavaScript validation, and deployment succeeded; the offline edition regenerated successfully and contains the visibility-aware scheduler. Real-browser tab-switch/performance profiling remains pending. Do not mark performance completed until measured.


## 2026-12-13 — Multiplayer responsiveness and stuck drawing

- Multiplayer remains NEEDS IMPROVEMENT pending live two-client testing.
- Reduced repeated full-world synchronization: relay snapshots now have a 2500 ms minimum, while the browser uses 2500/3000/3500 ms pacing based on world size. Reliable drawing strokes remain immediate.
- Moved pointer release/cancel handling to `window` and added a window-focus-loss cleanup so drawing cannot remain active after releasing outside the canvas or switching away.
- Local HTTP server redirects missing HTML page routes to `/`, while missing asset requests still return 404.
- Server updater version: 1.4.6. Static source inspection only; actual frame-time profiling and live multiplayer draw/stop tests remain outstanding.
