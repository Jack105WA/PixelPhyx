# PixelPhyx Multiplayer Server

A standard self-hosted HTTP and WebSocket relay on port 3000. It serves a local copy of PixelPhyx and handles multiplayer lobbies and synchronization. It does not require Tailscale, tunnel services, TLS certificates, or firewall setup scripts.

## Start

1. Install Node.js 20 or newer.
2. Run `Start Server.bat`.
3. Open `http://localhost:3000/` on the host computer.
4. Other devices on the same network can open `http://HOST-LAN-IP:3000/`.

The hosted game page connects to `ws://HOST:3000/pixelphyx`. For internet hosting, forward TCP port 3000 on your router to the host computer and have remote players open `http://YOUR-PUBLIC-IP:3000/`.

**Important:** GitHub Pages uses HTTPS, and browsers block insecure remote `ws://` connections from HTTPS pages. Players using this standard port-forwarded server should open the HTTP game address served by the host, not the GitHub Pages HTTPS page.

The launcher does not create or change Windows Firewall rules. If Windows blocks inbound connections, configure the firewall manually. The server does not change router or system settings.

## Multiplayer

The player who creates a lobby is the authoritative simulation host and runs the simulation in their normal browser tab. The relay routes lobby membership, join approval, operations, snapshots, rope state, and cursor updates.

The server starts listening before refreshing its local website cache. A failed website download does not stop the WebSocket relay, but the local game page returns HTTP 503 until website files are available.

## Updating

The launcher checks `Server/version.json` and refreshes server runtime files from the repository's `main` branch when the version changes. Missing files are repaired automatically. Existing `config.yml` files are preserved.

## Configuration

Edit `config.yml` to change `server.bind`, `server.port`, `server.max_players`, `server.lobby_count`, and network snapshot, cursor, payload, and buffer settings.

Downloaded website files are stored in `Server/Website`. Room state is held in memory and is not saved to disk. The WebSocket endpoint is `/pixelphyx`.


Unknown page URLs opened in a browser are redirected to the server's game page (`/`). Missing asset files still return HTTP 404 so broken JavaScript, CSS, and WASM resources are not silently replaced with HTML.

Full-world corrective snapshots are paced no faster than every 2.5 seconds to reduce network and serialization overhead. Player drawing strokes continue to synchronize immediately through the multiplayer event channel.
