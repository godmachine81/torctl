# TorCtl

TorCtl is a client-and-server toolkit that turns any Linux machine on your local network into a shared Tor SOCKS5 proxy (`:9050`). You run the server daemon on one host machine, then install the lightweight client on any other Linux computer on your network to route traffic through Tor, control the daemon remotely, and rotate exit nodes on demand or automatically whenever a connection times out or hits an error.

## How It Works
- **Server Instance (`:9050`):** Runs on a host machine of your choice, exposing a shared SOCKS5 proxy with stream isolation so devices on your local network can route apps or browsers through Tor without installing Tor everywhere.
- **Remote Client (`torctl`):** Installs on any Linux workstation on your network so you can check daemon status, request a fresh IP address, or switch exit countries from your terminal.
- **Automatic Recovery:** Cycles to a new Tor circuit automatically if an exit node stalls, times out, or throws connection errors, and sends clean desktop alerts when your IP changes.

## Quick Start
1. **Set Up the Server:** On the machine that will host the proxy, run `sudo ./install-server.sh <user> [user@client]`.
2. **Set Up a Client:** On any Linux machine you want to control the proxy from, run `./install-client.sh <server-ip>`.
3. **Read the Guides:** Walk through `docs/INSTALL.md`, `docs/FIREFOX_SETUP.md`, and `docs/TROUBLESHOOTING.md` for step-by-step setup and browser configuration.

## CLI Commands
- `torctl start | stop | restart | status` — Start, stop, restart, or check the health of the Tor server daemon.
- `torctl newip` — Request a new Tor circuit (`SIGNAL NEWNYM`) to get a different exit node.
- `torctl clean-ip` — Keep rotating circuits until the proxy confirms a fresh, working exit IP.
- `torctl country <cc>` — Restrict exit nodes to a specific two-letter country code (for example, `us` or `de`).

## Companion Projects
- **vpnctl** — A WireGuard SOCKS5h counterpart (`:1080`) for routing individual commands through a VPN tunnel without changing your system-wide network routes.
- **duckai-bridge** — A self-hosted, OpenAI-compatible local API (`:9000/v1`) powered by a pool of rotating VPN tunnels.

## Credits & License
- Built on top of the open-source Tor Project daemon and control protocol.
- Maintained by **Ricky Lance Poore** (`TekPro@duck.com`). See the `LICENSE` file for usage and distribution terms.
