# Browser-Hosted WebRTC Multiplayer Migration

## Goal

Replace the self-hosted Node.js WebSocket relay with browser-hosted peer-to-peer multiplayer.

The deployed GitHub Pages application must remain the only game download players need. Players should open the same HTTPS page, create or join a room, and exchange simulation data without installing Node.js, downloading a launcher, or entering a server address.

## Non-negotiable browser constraints

- A normal web page cannot open a listening TCP or WebSocket port.
- GitHub Pages cannot spawn a background process or host a WebSocket endpoint.
- A browser cannot accept arbitrary inbound WebSocket connections.
- WebRTC data channels can carry gameplay data directly between browsers, but peers still need an initial signaling exchange to discover and negotiate a connection.
- NAT/firewall traversal is not guaranteed with STUN alone. Some networks require TURN relaying; that is a network relay, even though it is not a game-state server.

Therefore, "the host browser is the server" means the host owns the room and authoritative simulation, while a signaling service only helps peers establish their direct WebRTC connection. It cannot mean zero infrastructure of any kind for arbitrary players on the public internet.

## Target architecture

```text
Player browser (host)  <------ WebRTC data channel ------>  Player browser (guest)
       |                                                        |
       +---------------- signaling broker ---------------------+
                    setup / discovery only
```

- The room creator's tab is the authoritative simulation host.
- The signaling broker is used only to exchange peer connection metadata; it must not carry simulation snapshots, strokes, operations, cursor updates, or world state.
- Once connected, peers exchange all game messages through WebRTC data channels.
- The existing snapshot codec and synchronization logic should remain transport-independent wherever possible.
- The host assigns peer numbers, maintains the roster, validates guest messages, handles join approval, and broadcasts state.
- Room codes identify the host peer. Lobby discovery must either be implemented through a lightweight signaling presence feature or removed from the UI; do not pretend a browser can enumerate rooms without a rendezvous mechanism.
- Host departure ends the room unless host migration is explicitly implemented and tested.

## Migration plan

1. **Transport boundary:** isolate the existing message/event interface from the WebSocket implementation. Keep the public multiplayer API used by main.js stable.
2. **Peer connection lifecycle:** add a browser-only WebRTC transport with a signaling adapter. Support host creation, guest connection by room code, reliable and unreliable data channels, disconnect handling, and cleanup.
3. **Room protocol:** implement host-assigned player IDs, roster updates, join requests/approval, room leave, and host disconnect behavior over peer messages.
4. **Synchronization integration:** connect existing operation, stroke, snapshot, rope, and cursor messages to the new transport. Preserve reliable delivery for edits and snapshot chunks; use an unreliable channel for cursors and transient updates.
5. **UI cleanup:** remove server address, Connect to server, and server terminology. Replace with Create room, Join by code, copy/share code, and player/connection status. Do not show public lobby discovery unless the signaling provider actually supports it.
6. **Offline compatibility:** keep multiplayer disabled in the generated single-file offline build.
7. **Verification:** test two and three browser tabs, two separate devices/networks, join approval, snapshot transfer, edits in both directions, host departure, reconnect, and Pages HTTPS deployment. Explicitly record cases where TURN is required.

## Implementation rules

- Do not add a Node.js runtime requirement to the browser client.
- Do not add a game-state server or move simulation state to a third-party backend.
- Do not silently fall back to localhost or a self-hosted WebSocket URL.
- Do not claim universal connectivity until TURN behavior has been tested.
- Keep TypeScript and generated JavaScript paired.
- Update ARCHITECTURE.md, DEVELOPMENT_STATUS.md, CURRENT_CONTEXT.md, and CHANGELOG.md as implementation progresses.
- Do not mark multiplayer functional until real multi-browser and multi-network tests pass.

## Current status

**IN PROGRESS — design and transport migration not yet implemented.**

The current production client still uses the Node.js WebSocket relay. This document records the target architecture; it does not change runtime behavior.
