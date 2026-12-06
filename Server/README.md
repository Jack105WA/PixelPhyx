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

For Tailscale, the server creates its own secure WebSocket listener. It does **not** use or enable Tailscale Serve. On startup it reads this device's MagicDNS hostname, obtains/refreshes a Tailscale TLS certificate with `tailscale cert`, and listens for WSS on port 3443 by default. The console prints the exact `wss://<device>.<tailnet>.ts.net:3443/pixelphyx` address. Enter the hostname (or the printed WSS URL) in PixelPhyx. Both players must be signed into the same tailnet, and the tailnet ACL must permit the connection. HTTPS certificates must be enabled for the tailnet because browsers require a publicly trusted certificate; this is a Tailscale certificate requirement, not a Serve requirement. The certificate is refreshed at startup and checked every 24 hours, with at least seven days of remaining validity requested.

The launcher creates Windows Firewall rules for both the local relay port and secure TLS port. If using a custom `tls_port`, the firewall helper reads it from `config.yml`.

For public internet access outside Tailscale, a trusted TLS reverse proxy is still required for WSS. Plain `ws://` is supported only from non-HTTPS pages or local development.
## Configuration

Edit config.yml: server.bind, server.port, server.max_players, server.lobby_count; and network.snapshot_interval_ms, network.rope_update_interval_ms, network.cursor_updates, network.cursor_update_interval_ms, network.snapshot_chunk_bytes, network.max_snapshot_bytes, network.max_payload_bytes, network.max_buffered_bytes.

Downloaded website files are stored in Server/Website. Room state is held in memory and is not saved to disk.
