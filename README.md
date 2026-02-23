# Umbrel Custom App Store

This repository is a custom Umbrel app store with one app:

- `alex-pi-hole`: Pi-hole (network-wide ad blocking DNS server)

## Add this store to Umbrel

1. Push this repository to GitHub (or another git host reachable by your Umbrel).
2. In Umbrel App Store, open **Community App Stores**.
3. Add your repository URL (for example: `https://github.com/<your-user>/<your-repo>`).
4. Refresh Community App Stores, then install **Pi-hole**.

## Notes for Pi-hole

- Pi-hole exposes DNS on port `53/tcp` and `53/udp`.
- After installing, point your router or clients' DNS to your Umbrel device IP.
- If another DNS service is already using port `53` on Umbrel, stop or reconfigure it before installing Pi-hole.
