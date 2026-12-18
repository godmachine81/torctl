# torctl — Linux LAN Tor SOCKS5 Gateway & Circuit CLI

Shared, LAN-only Tor SOCKS5 proxy (`:9050`) with stream isolation, `torctl` (`start|stop|restart|status|newip|clean-ip|country`), and non-intrusive desktop notifications.

## Quick Start
1. Server: `sudo ./install-server.sh <user> [user@client]`
2. Client: `./install-client.sh <server-ip>`
3. Docs: See `docs/INSTALL.md`, `docs/FIREFOX_SETUP.md`, and `docs/TROUBLESHOOTING.md`.

## License & Attribution

Developed and maintained by **Ricky Lance Poore** (TekPro@duck.com) as an open-source personal project shared freely with the community.

- **Free to Use & Redistribute:** You are welcome to use, modify, and redistribute this software for personal or commercial purposes under the terms of the accompanying `LICENSE` file.
- **Commercial Credit Courtesy:** If you incorporate this project into a commercial product or paid service, please include visible attribution crediting **Ricky Lance Poore** in your documentation, about page, or release notes.

## Companion Projects
- **[vpnctl](https://github.com/godmachine81/vpnctl)** — WireGuard SOCKS5h counterpart (`:1080`) for per-command VPN tunneling with zero system-wide route changes.
- **[duckai-bridge](https://github.com/godmachine81/duckai-bridge)** — Self-hosted OpenAI-compatible LAN API (`:9000/v1`) powered by a self-cycling WireGuard pool.
