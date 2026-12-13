# Architecture

## System overview

PixelPhyx has four cooperating runtime areas:

1. **Browser client** — renders the interface, captures user input, schedules local simulation, and coordinates modules.
2. **Rust/WebAssembly engine** — owns performance-sensitive grid simulation, chemistry, rendering, and selected geometric/input operations.
3. **Multiplayer transport and relay** — exchanges operations and snapshots between clients through a self-hosted WebSocket server. The room host runs the authoritative simulation.
4. **Offline build** — packages the same browser runtime and generated WASM into a single HTML file with multiplayer disabled.

GitHub Actions builds the WASM package, generates the offline edition, and deploys the website.

## Online browser data flow

```text
Browser input / UI
       |
       v
Website/js/main.js  <----> UI shell / life / material helpers
       |
       +----> wasm-engine.js ----> Website/pkg/ ----> Rust WASM
       |                              |
       |                              +--> chemistry
       |                              +--> grid / particle movement
       |                              +--> ropes / rigid bodies
       |                              +--> rendering / compositing
       |                              +--> pointer mapping / painting
       |
       +----> physics-engine.js (rope contacts and airborne particles)
       |
       +----> netcode/multiplayer.js
                    |
                    +--> ws-rooms.js
                    +--> ws-sync.js
                    +--> ws-codec.js
                    |
                    v
             WebSocket relay (Server/server.js)
                    |
                    v
             Host-authoritative room simulation
```

The exact call sequence is owned by the runtime. Keep module boundaries stable and inspect callers before moving responsibilities.

## Simulation ownership

- Browser event capture, tool selection, UI, local storage, and application orchestration remain JavaScript/TypeScript.
- Rust/WASM provides the grid/particle step, chemistry, rendering, rope stepping, rigid-body stepping, pointer coordinate mapping, brush rasterization, and related performance-sensitive functions.
- The separate JavaScript physics module currently handles rope contacts and airborne-particle interactions. Do not migrate or duplicate these behaviors without tracing their shared arrays and update order.
- Material IDs and parallel per-cell arrays are shared contracts. Treat changes to IDs, dimensions, typed-array lengths, or serialization as cross-system changes.

## Multiplayer flow

- The client netcode is separated into transport/room handling, binary codec, and synchronization.
- Clients send edits/operations to the room host; the host validates/receives approved operations, applies them, assigns ordered revisions, and relays them to peers.
- The host sends chunked world snapshots and rope state. Clients apply host state and use revisions to avoid stale snapshots overwriting newer operations.
- Cursor updates are low-reliability presence data; gameplay edits and required snapshot chunks use reliable delivery.
- The server manages lobby membership, join approval, and message routing. The player who creates a room is the simulation authority and runs the simulation in their normal browser tab; the relay does not launch a hidden browser. Host departure requires authority reassignment.
- Room/world state is in memory. It is not durable storage.
- A browser served over HTTPS cannot connect to a plain `ws://` endpoint; configure a TLS reverse proxy and WSS.

## Offline flow

```text
Website source + Website/pkg + shared assets
                 |
                 v
       Offline/build-offline.mjs
                 |
                 v
        Offline/offline.html
                 |
                 v
       Browser opened via file://
```

The generator strips online module imports, embeds the generated WASM glue and binary, inlines the font and pencil icon, and installs an offline multiplayer adapter that rejects multiplayer use. Keep the output self-contained: no external scripts, updater, or raw GitHub dependencies.

## Build and deployment

- `.github/workflows/build-wasm.yml`: builds `Website/wasm` with `wasm-pack` and commits generated `Website/pkg/` output to `main`.
- `.github/workflows/offline-build.yml`: validates the generator, rebuilds `Offline/offline.html`, checks that it is self-contained, and commits changed output.
- `.github/workflows/pages.yml`: compiles website and server TypeScript, syntax-checks browser JS, copies `Website/`, root `assets/`, and offline HTML into the Pages artifact, then deploys GitHub Pages.

Generated artifacts are currently committed by the WASM/offline workflows. The root README's statement that WASM artifacts are not committed is inconsistent with the current workflow and tree; resolve this explicitly rather than relying on either statement.

## Architecture change checklist

Before moving or replacing a subsystem:
1. Identify the current owner and all callers.
2. Document input/output shapes and shared state.
3. Decide which runtime owns the behavior (JS or Rust), avoiding duplicated implementations.
4. Preserve online/offline initialization and multiplayer serialization.
5. Update tests and all affected architecture/status docs.


## Particle rendering variation

The Rust renderer derives a small brightness variation from each cell's index and material ID. This is deterministic and allocation-free, so the same cell location does not flicker between frames and no extra multiplayer/offline state is serialized. The variation is visual only; it does not modify material data or simulation behavior. A particle can receive a different shade after moving to another cell.


## Multiplayer error propagation

- The WebSocket client rejects pending request promises when the relay sends an error, rather than leaving the UI to time out.
- Asynchronous relay errors are also passed to the application callback so failures that occur after the initial room response (such as headless simulation startup) remain visible to the user.


## Relay startup and website cache

- The HTTP/WebSocket listener binds to the configured server address and port before the optional local website cache is downloaded or refreshed.
- Multiplayer clients can connect while website files are downloading. The local game page returns HTTP 503 until `Server/Website` contains the required files.
- Website download failure is logged without taking down the relay. This keeps transport availability independent from the local static-site cache.


## Standard self-hosted WebSocket transport

- The relay uses a normal HTTP listener and WebSocket endpoint on the configured port (3000 by default).
- The server-hosted game page uses the same host and port for HTTP assets and `ws://` multiplayer connections.
- Remote players should open the HTTP page served by the host. Browsers block remote plain WebSocket connections initiated from HTTPS pages, so GitHub Pages is not the remote entry point for this non-TLS setup.
- The launcher does not configure Windows Firewall, router port forwarding, Tailscale, TLS certificates, or tunnels. Network access is configured outside the server.

## Interpolation-aware erase path

- The main runtime renders moving grid particles on a separate interpolation canvas between simulation ticks. Their authoritative material and per-cell state remain at the destination grid index while the visual position is interpolated from source to destination.
- Erasing must therefore test the brush segment against each particle's current interpolated position, not only paint empty grid cells. `eraseSegment` performs the WASM grid erase, clears matching destination cells and parallel material/velocity/color state, then rebuilds `movingParticles`, `moveByDestination`, `movingDestinations`, and pending snapshot movement entries from the surviving grid state.
- Local pointer samples are connected into erase segments, and remote erase strokes use the same segment path. This prevents gaps between pointer events and stale interpolation overlays from restoring deleted pixels.


## Multiplayer lobby controls

- The multiplayer dialog's Create Lobby button connects to the configured WebSocket relay if needed, then creates a room. The browser tab that creates the room is the authoritative simulation host.
- The create control is disabled while already in a room. Leaving is handled only by the separate Leave server action; creating a lobby never doubles as a stop-server command.
- The control does not launch the Node.js relay process. A reachable relay must already be running. The recommended LAN workflow is for players to open the host's HTTP server address so the page and WebSocket endpoint share the same origin.


## Multiplayer connection address recovery

- When PixelPhyx is opened from the relay's own HTTP page, the WebSocket endpoint is always derived from that page's origin. A previously saved remote address must not override the host page.
- Saved server addresses are used from HTTPS-hosted pages, where a separate WSS endpoint must be configured. This prevents stale localStorage values from silently sending the server-hosted game to an old host.
- Connection errors include the attempted WebSocket URL and a direct server-availability hint.

## Background-tab scheduling and resume

- The browser animation loop is suspended on `visibilitychange` when the document becomes hidden. This prevents hidden-tab CPU/GPU work from continuously advancing the simulation and rendering full frames.
- When the page becomes visible again, the frame clock, FPS sample, and interpolation accumulator are reset before one fresh render and normal scheduling resumes. Time spent in a background tab is intentionally not simulated, avoiding a catch-up burst.
- The elapsed-time clamp is 100 ms and the existing eight-step per-frame ceiling remains as a secondary safeguard against unusually long foreground stalls.
- This affects browser scheduling only; Rust/WASM simulation, multiplayer authority, and serialized world state are unchanged.


## Multiplayer snapshot pacing and pointer release

- Full-world snapshots are corrective synchronization, not the live drawing transport. Drawing strokes continue to travel immediately through the reliable stroke event path.
- The relay enforces a minimum 2500 ms interval for full-world snapshots (up to the existing 5000 ms ceiling), reducing repeated world serialization, compression, and large chunk bursts. The browser uses slower pacing for larger grids: 2500 ms for small/medium, 3000 ms for large, and 3500 ms above 100,000 cells.
- Pointer release and cancellation are observed at the window level, not only on the canvas wrapper. Losing window focus also clears active drawing/rope/leafblower input state, preventing a stroke from remaining active when the pointer is released outside the canvas or browser window.
- Missing browser-page routes on the local HTTP server redirect to `/` only for HTML navigations. Missing scripts, stylesheets, WASM, and other asset requests retain a real 404 so the browser does not receive the game HTML in place of an asset.
