# Agent Documentation Changelog

## 2026-11-20 — Initial documentation set

- Added the missing root `Agents/` directory required by `AGENTS.md`.
- Added current project context, codebase structure, coding rules, development status, architecture, WASM guide, and this changelog.
- Documented the current online/offline/server architecture from the repository's `main` branch.
- Recorded the discrepancy between the README's generated-WASM statement and the tracked `Website/pkg/` output/CI workflow.
- No application source code or runtime behavior was changed.

## 2026-11-21 — Updated Manage and TNT icons

- Replaced the custom-material manager gear with `assets/Manage.svg`.
- Replaced the TNT material's text glyph with `assets/elements/tnt.svg`.
- Updated the offline generator to inline both SVGs and include them in the offline build hash.


## 2026-11-21 — Seed traversal through grass

- Seeds now pass through grass and grass-tip cells instead of treating the foliage canopy as a solid barrier.
- Planting placement detects soil beneath up to eight grass cells, allowing seed placement on established grass.
- Traversed grass blades are temporarily cleared and remain eligible to regrow from supported soil.
- Updated the TypeScript and JavaScript runtimes plus the standalone offline HTML bundle.


## 2026-11-21 — Removed placeable Grass material

- Removed Grass from the selectable Materials palette and custom-material particle choices.
- Preserved procedural grass growth, grass rendering, seed passage through grass, and all internal material ID/color handling.
- Updated online TypeScript/JavaScript sources and the initial palette count.


## 2026-11-21 — Stop seeds sinking into porous soil

- Seeds stop at the first soil contact, including beside empty pockets, rather than falling through gaps in loose ground.
- Seed germination checks the contacted soil's moisture directly. Grass remains pass-through foliage.
- Updated online and offline Life implementations. Browser runtime testing remains pending.


## 2026-12-06 — Particle color variation and UI refinement

- Added stable, deterministic color variation to Rust/WASM particle rendering.
- Added Rust tests covering variation stability, bounds, and empty-cell neutrality.
- Refined interface spacing, panel surfaces, toolbar controls, canvas border, and purple accents.


## 2026-12-06 — Server updater branch recovery

- Confirmed `main` is the repository's only branch; `local-server` does not exist.
- Bumped `Server/version.json` to `1.3.5` so existing launchers that already have `1.3.4` force-refresh the server runtime files from the launcher's configured `main` raw-content URL.
- The refresh preserves the local `config.yml`; the website downloader already uses `main` and is unchanged.
- Launcher refresh and a real Windows server startup still need verification on a host PC.


## 2026-12-06 — Erase interpolated particles

- Fixed erasing particles while they are between simulation cells during frame interpolation.
- Erase strokes now detect particles at their currently rendered interpolated positions, clear the authoritative destination cell and its per-cell state, and invalidate the stale movement record so the overlay cannot redraw it.
- Updated the paired Website/js/main.ts and Website/js/main.js runtime sources. Browser regression testing and offline bundle regeneration remain pending.


## 2026-12-06 — Multiplayer material validation

- Fixed the WebSocket relay rejecting built-in material IDs 29–35 in stroke events. The game defines built-in material IDs through 35, so the old upper bound of 28 silently discarded valid player strokes.
- Updated `Server/server.ts` and its paired runtime `Server/server.js`; bumped the server version to 1.3.6 so existing installations refresh.
- Static source validation only; a live two-player multiplayer session and Windows updater run still need host-side verification.


## 2026-12-06 — Persistent particle color variation

- Replaced position-derived shading in the active renderer with a per-cell random shade initialized when a cell becomes occupied.
- Particle shades are carried with Rust grid movement, custom-material movement, and JavaScript physics moves, and are reused by the interpolated-particle overlay.
- Updated the WASM rendering API to accept the shade buffer. The shade remains visual-only and is not serialized in multiplayer snapshots.
- Rust/WASM package build completed successfully; TypeScript compilation, browser JS syntax validation, offline bundle generation, and GitHub Pages deployment passed. Manual browser rendering and multiplayer visual checks remain pending.


## 2026-12-06 — Multiplayer server connection URL

- Fixed the default multiplayer WebSocket URL to use the configured server address, or the current hostname on port 3000, instead of the GitHub Pages origin and `/pixelphyx` path.
- This allows the Online menu to connect to the self-hosted relay endpoint expected by `Server/server.js`.
- Updated the paired `Website/js/netcode/multiplayer.ts` and `.js` sources. GitHub Pages build and live lobby creation still require verification.


## 2026-12-06
- Fixed: particle shades reshuffling on multiplayer snapshots; shades are now deterministic and preserved for unchanged cells.
- Fixed: default multiplayer address on public HTTPS pages now targets a local relay.
- Changed: small UI polish (touch targets, reduced motion, scrollbars, button states).


## 2026-12-06 — Enable lobby creation before connecting

- Removed the initial disabled state from the Create server button. Clicking it now uses the existing connection flow and reports a connection error if the local or configured relay is unavailable.
- This removes the requirement to press Connect to server first; a running relay is still required.


## 2026-12-06 — Repair Create server click handling

- Moved lobby creation to a document-level capture-phase click handler so the action is not lost to modal/gallery event handlers.
- Added an immediate activity-log entry and clearer error reporting when lobby creation starts or fails.


## 2026-12-06 — Expose multiplayer startup errors

- Replaced the no-op runtime logger with console diagnostics.
- WebSocket server errors now reject pending request waiters and are surfaced to the user, including asynchronous headless-simulation startup failures that arrive after room creation.
- Updated paired TypeScript and JavaScript sources.


## 2026-12-06 — Multiplayer lobby host fallback

- Removed the mandatory hidden headless-browser launch from room creation.
- The room creator remains the authoritative simulation host in their normal browser tab, using the existing host-authoritative snapshot and operation synchronization.
- Updated the server runtime pair and server README; bumped the server updater version to 1.3.7.
- Live multiplayer and Windows updater verification remain pending.


## 2026-12-06 — Remove Playwright from server install

- Removed the unused Playwright dependency and headless-browser installation step. Lobby creation no longer needs a second browser process.
- Bumped the server updater version to 1.3.8.


## 2026-12-06 — Start relay independently from website download

- Fixed a startup dependency where the relay did not listen on port 3000 until every website file had downloaded successfully from GitHub.
- The HTTP/WebSocket server now starts first; the website cache refresh runs in the background and logs failures without stopping multiplayer transport.
- Added explicit listener startup errors and a `Status: Listening` message. Bumped the server updater to 1.3.9.


## 2026-12-06 — Secure Tailscale WebSocket transport

- Added automatic Tailscale Serve setup on server startup when the Tailscale CLI is available, providing TLS termination for remote HTTPS-origin browser clients.
- Updated the connect dialog to accept `https://` Tailscale Serve hostnames, convert them to `wss://`, and default secure connections to port 443. Plain WebSocket connections retain port 3000.
- Bumped server updater to 1.4.0 and documented the secure connection requirements.


## 2026-12-06 — Direct Tailscale TLS multiplayer

- Added a separate HTTPS/WSS listener to the Node relay, using the device's MagicDNS hostname and a certificate issued/refreshed by `tailscale cert` at startup.
- Removed the requirement to configure Tailscale Serve. The default secure port is 3443; the existing local HTTP/WebSocket port remains 3000.
- Updated the Windows firewall helper, server configuration and updater version, server README, and client URL normalization so HTTPS/WSS addresses use port 3443.
- Live certificate, Windows firewall, and two-player tests remain pending.


## 2026-12-06 — Interpolation erase follow-up

- Replaced point-only interpolation cleanup with a segment-aware erase routine that checks the current interpolated particle position against the complete brush segment.
- Erasing now clears the particle's destination cell, color, velocity, and per-cell physics fields, then rebuilds movement indexes and removes stale pending snapshot moves.
- Connected consecutive local pointer samples and remote erase stroke points, preventing gaps in erase strokes and stale overlay particles.
- Updated `Website/js/main.ts` and `Website/js/main.js`. CI and browser verification are pending.


## 2026-12-06 — Automatic secure multiplayer fallback

- Added an automatic LocalTunnel fallback when direct Tailscale TLS setup is unavailable. The server prints a temporary WSS URL on standard port 443.
- Updated the client to default secure WebSocket URLs to port 443 unless a port is explicitly supplied.
- Removed stale insecure remote `ws://` addresses from saved browser settings on HTTPS pages.
- Updated the server updater to version 1.4.2 and added automatic installation of the LocalTunnel dependency.
- Live tunnel and two-client multiplayer tests remain pending.


## 2026-12-06 — Restore standard multiplayer server

- Removed Tailscale-specific certificate and hostname handling, direct TLS listener, and automatic LocalTunnel fallback.
- Returned the server to one standard HTTP/WebSocket listener on port 3000.
- Removed Windows Firewall setup prompts and deleted the firewall helper script.
- Removed obsolete Playwright and LocalTunnel dependencies and updated the server version to 1.4.3.
- Preserved manually saved server addresses in the browser client.

## 2026-12-07
- Gas displacement and oil layering in Rust grid physics.
- Multiplayer address handling, identity on join, server liveness (1.4.4).
- UI redesign to graphite tokens, swatches, line icons, keycaps.


## 2026-12-08
- Fixed GitHub Pages build failure by resolving merge-conflict markers in the website TypeScript source and paired JavaScript runtime.
- Cleaned the same conflict markers from the affected agent documentation.

- Follow-up: removed merge-conflict markers from the paired server TypeScript/JavaScript files after the Pages compile step identified them.


## 2026-12-12 — Multiplayer markup conflict cleanup and fixed canvas viewport

- Removed unresolved merge-conflict markers from the multiplayer dialog in Website/index.html and selected the current main-branch dialog variant.
- Resolved stale conflict markers in Server/version.json and the generated Offline/offline.html metadata header.
- Updated Website/js/main.ts and Website/js/main.js so the world, interpolation, and cursor layers share a centered 16:9 viewport fitted against a 1920×1080 base. The simulation grid dimensions remain unchanged by display resizing.
- Static source changes only. TypeScript compilation, offline regeneration, browser resizing/input tests, and multiplayer host/client tests have not been run. The standalone relay is not removed by this change.


## 2026-12-12 — Multiplayer Start/Stop server control

- Renamed the room creation action to Start Server and made it a host-aware toggle.
- Starting connects to the configured relay and creates a room with the current browser as the authoritative simulation host. The button remains in the multiplayer dialog and changes to Stop Server.
- Stopping leaves the hosted room and resets the room/player UI. The button is disabled for players who joined someone else's room.
- This does not start the Node.js WebSocket relay; that process must already be running and reachable. Static GitHub Pages cannot launch it.
- Updated Website/index.html and paired Website/js/main.ts / main.js sources. Runtime two-browser verification remains pending.


## 2026-12-13 — Restore same-origin multiplayer connection

- Fixed stale saved server addresses overriding the PixelPhyx relay origin when the game is opened from the relay's own HTTP page.
- Kept saved-address behavior for HTTPS-hosted pages and improved connection failure diagnostics to include the attempted WebSocket endpoint.
- Updated the TypeScript source and paired browser JavaScript runtime. Live multiplayer verification remains pending.


## 2026-12-13 — Remove Start Server toggle

- Replaced the Start Server / Stop Server toggle with a Create Lobby action.
- Creating a lobby now only creates a room; it no longer doubles as a server-stop control. Players leave through the dedicated Leave server action.
- Updated Website/index.html and the paired Website/js/main.ts / main.js runtime files.
- Static source checks confirm the old Start Server label and Stop Server toggle are gone. Live host/client synchronization still requires testing against a running relay.


## 2026-12-13 — Server updater repair and firewall setup removal

- Fixed the server launcher updater returning 404 after installing README.md. It attempted to download `Start Server.bat` while that same launcher was already running; the launcher is no longer included in its own remote repair list.
- Bumped the server version to 1.4.5 so existing installations detect the update.
- Confirmed the current launcher and server README do not create Windows Firewall rules; no `netsh advfirewall` or `New-NetFirewallRule` setup remains in the searched server sources.

## 2026-12-13 — Background-tab performance

- Suspended the animation/simulation loop while the document is hidden and restart it with a reset frame clock and interpolation accumulator when visible.
- Removed background catch-up work and reduced the foreground elapsed-time clamp from 250 ms to 100 ms. Kept the existing bounded eight-step simulation limit.
- Updated the paired Website TypeScript and JavaScript runtime files. Browser profiling, tab-switch stress testing, and offline bundle regeneration/deployment remain to be verified.


## 2026-12-13 — Multiplayer responsiveness, input release, and HTTP fallback

- Reduced full-world snapshot traffic by enforcing a 2500 ms minimum relay interval and using 2500/3000/3500 ms browser pacing based on world size. Reliable stroke events remain immediate.
- Moved pointer-up and pointer-cancel handling to the window and added blur cleanup, fixing the case where releasing outside the canvas could leave drawing active.
- Added a local-server fallback redirect to `/` for missing HTML navigation routes; missing static assets continue returning HTTP 404.
- Updated paired `Website/js/main.ts` and `Website/js/main.js`, paired `Server/server.ts` and `Server/server.js`, `Server/config.yml`, and `Server/version.json` (1.4.6).
- Live two-browser synchronization, stop-drawing behavior, and frame-time profiling remain unverified.
