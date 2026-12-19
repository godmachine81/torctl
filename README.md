# torctl

Cross-distro Linux LAN Tor SOCKS5 proxy (`:9050`), circuit rotation CLI, and desktop notifier.

## Key Features
- **LAN Gateway:** Runs a shared local SOCKS5 proxy on port `9050` with stream isolation.
- **Circuit Control:** Manage services, request fresh exit nodes, or pin countries via `torctl`.
- **Desktop Alerts:** Debounced notifications report IP and circuit updates cleanly.

## Quick Start
1. **Server:** Run `sudo ./install-server.sh <user> [user@client]` on the gateway machine.
2. **Client:** Run `./install-client.sh <server-ip>` on LAN workstations.
3. **Guides:** Read `docs/INSTALL.md`, `docs/FIREFOX_SETUP.md`, and `docs/TROUBLESHOOTING.md`.

## CLI Commands
- `torctl start | stop | restart | status` — Control and inspect the Tor daemon.
- `torctl newip` — Request a new Tor circuit (`SIGNAL NEWNYM`).
- `torctl clean-ip` — Rotate circuits until a fresh exit IP is verified.
- `torctl country <cc>` — Pin exit nodes to a two-letter country code (e.g., `us`, `de`).

## Companion Projects
- **vpnctl** — WireGuard `SOCKS5h` gateway (`:1080`) for per-command VPN routing.
- **duckai-bridge** — Local OpenAI-compatible LAN API (`:9000/v1`) backed by rotating tunnels.

## Credits & License
- Built on the open-source Tor Project daemon and control protocol.
- Maintained by **Ricky Lance Poore** (`TekPro@duck.com`). See `LICENSE` for terms.
