# Rome's Drivers 2.0.1 — The update check connects

> Released 10 December 2026. Download: [Rome-Drivers-2.0.1.exe](./Rome-Drivers-2.0.1.exe)

> SHA-256 `9de57bf3496870ddf4576a29ab210634a4dce831db6d8ed14c6c6cafe2793cf9`

## Fixed

- **The update check could not reach the server.** It runs at launch, before any other page has touched the network, so it used the protocol defaults .NET 4.0 negotiates by itself. GitHub and the release host refuse those, and the check failed with `Could not create SSL/TLS secure channel` every time. The checker now raises TLS 1.2 itself, before its first request.
- **Updating used the same floor.** The download path now applies the same connection fix, so an available update actually installs.
- **A failed check now records why.** The reason is kept in `prefs.ini` under `update.error`, so a question about the update dot is answered by the file instead of a screenshot.
- The three catalogue paths that set the protocol now add to it instead of replacing it, so nothing can quietly drop TLS 1.2 back out.

## Unchanged

- Everything 2.0.0 shipped carries over: Scan, Update, Boost, Hardware, Tools, Upgrade, Settings, the licence, the channel.

## Verified

- 2.0.0 on the same machine reports the server unreachable; 2.0.1 reports Up-to-Date. Same network, same host, different build.
- Fresh install of 2.0.1 against the live channel: `Up-to-Date — Current version 2.0.1 is already the latest version.`
- The archive hash on the channel matches the binary in users' hands.
