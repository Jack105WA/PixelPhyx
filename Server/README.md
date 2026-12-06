# PixelPhyx Multiplayer Server

The server starts its HTTP/WebSocket relay immediately, then downloads the current game website from the main branch (Website/) into Server/Website in the background. It serves that local copy and relays multiplayer traffic. A failed or slow website download no longer prevents multiplayer connections; the local game page returns HTTP 503 until its files are ready. The player who creates a lobby is the authoritative simulation host; their normal game tab runs the simulation. Creating a lobby does not launch a second browser process.

## Start

Run Start Server.bat. The launcher asks how to configure Windows Firewall before starting:
- **Tailscale only** allows TCP connections from Tailscale's 100.64.0.0/10 address range. This is the recommended option for private Tailscale hosting.
- **All networks** allows TCP connections from any remote address. Use this only if you intend to expose the server beyond your tailnet.
- **Skip** leaves Windows Firewall unchanged.

Windows displays a User Account Control prompt when administrator permission is needed to create the firewall rule. The rule is reused on later launches. An internet connection is needed the first time so the server can download the website files and install Node dependencies. The relay begins listening before the website download completes. Website downloads are cached; unchanged files are not downloaded again.

Requirements: Node.js 20+. No browser automation package, separate browser installation, Rust, Cargo, wasm-pack, C/C++ compiler, or local build toolchain is required by the server. Only the relay's small Node.js dependencies are installed. The browser WASM engine is precompiled by GitHub Actions on main and downloaded with the website. The server's npm packages are installed automatically by the launcher.

Open http://localhost:3000/ to play. The WebSocket endpoint is /pixelphyx. Creating a lobby keeps the creator as room owner and simulation host. Their browser performs the simulation and publishes authoritative snapshots/operations to connected players.

## Missing server files

The launcher repairs missing server files from GitHub before running Node. It always changes into its own folder and runs server.js using its absolute path, so starting the batch file from Downloads, Explorer, or another working directory does not change which server file is loaded.

## Remote players

For Tailscale, the server automatically attempts to configure Tailscale Serve on startup when the Tailscale CLI is installed and connected. Serve provides an HTTPS hostname with a valid certificate and proxies secure WebSocket traffic to the local relay. Copy the `https://...ts.net` hostname printed by `tailscale serve status` and enter that hostname in PixelPhyx. The game converts it to `wss://` on port 443. Do not enter the raw `100.x` Tailscale IP from the HTTPS GitHub Pages site: browsers block insecure `ws://` connections from HTTPS pages. Both players must be signed into the same tailnet, and the tailnet's access-control policy must permit the connection. The Tailscale-only firewall option restricts direct inbound connections to Tailscale's address range. Tailscale Serve requires HTTPS certificates to be enabled for the tailnet; if automatic setup reports that requirement, run `tailscale serve --bg 3000` after enabling HTTPS in the Tailscale admin console.

For public internet access, choose All networks, then forward TCP port 3000 to the hosting PC on your router. HTTPS deployments require a TLS reverse proxy and WSS.

## Configuration

Edit config.yml: server.bind, server.port, server.max_players, server.lobby_count; and network.snapshot_interval_ms, network.rope_update_interval_ms, network.cursor_updates, network.cursor_update_interval_ms, network.snapshot_chunk_bytes, network.max_snapshot_bytes, network.max_payload_bytes, network.max_buffered_bytes.

Downloaded website files are stored in Server/Website. Room state is held in memory and is not saved to disk.
