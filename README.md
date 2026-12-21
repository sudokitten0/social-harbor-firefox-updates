# social-harbor-firefox-updates

Mozilla-signed releases of the Social Harbor Firefox companion and the update feed Firefox reads to keep it current.

- **Feed:** [`updates.json`](https://raw.githubusercontent.com/sudokitten0/social-harbor-firefox-updates/main/updates.json). The companion's manifest points Firefox here (add-on ID `companion@socialharbor.local`).
- **Releases:** `Social-Harbor-Firefox-X.Y.Z.xpi` files, signed by Mozilla for self-distribution. Install one with **Add-ons and themes → gear → Install Add-on From File**. Firefox then checks this feed for later versions.

This repository holds only signed packages and the feed. The feed contains no server addresses, tokens or account data. The extension source and the release procedure live with the Social Harbor server. Each published file stays in place. A fix ships as a higher version.

The latest release is [Social-Harbor-Firefox-1.1.0.xpi](https://raw.githubusercontent.com/sudokitten0/social-harbor-firefox-updates/main/Social-Harbor-Firefox-1.1.0.xpi).
