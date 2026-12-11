# Rome's Drivers — update channel

This repository is the release host for Rome's Drivers. Two things live here:

| file | what it is |
|---|---|
| `update.json` | the manifest the app reads on every launch |
| `Rome-Drivers-<version>.exe` | the build that manifest points at |

The app fetches:

    https://raw.githubusercontent.com/olivia-romedrivers/romedrivers-updates/main/update.json

## Shipping an update

```powershell
$env:GITHUB_TOKEN = "ghp_..."          # once per window, repo scope
& C:\Users\Rome\rome-tools\publish\publish-release.ps1 `
    -Version 2.0.6 `
    -Headline "Faster scans" `
    -Notes "Scans finish sooner","Source list keeps your order","Italian translation fixed"
```

The script bumps `Brand.cs` + `AssemblyInfo.cs`, writes the entry into `VersionLog.cs`
(that is the in-app Version history), compiles, refuses to continue if the binary
did not actually refresh, copies it here, hashes it, rewrites `update.json` and
pushes both files to `main`.

`-DryRun` does everything except the push, if you want to look first.

## What the customer sees

1. The app polls this manifest quietly on launch, then every **fifteen minutes** while
   it stays open. Nobody has to close and reopen to be told.
2. Newer version found → an **Update now** strip pinned above the logo, an *Update available*
   notice on the rail, and the offer dialog. All of it lands on a running window.
3. Pressing the strip (or the dialog's button) downloads the exe, checks the sha256 against
   the manifest, swaps it, reopens the app.
4. The **What's New** popup opens by itself with the notes of that release, once per version,
   then files them under Version history forever.

## Rules

- Never reuse a version number.
- `sha256` in the manifest must match the uploaded exe or the app refuses the update.
- Keep `update.json` small: one line, no trailing newline needed.
| [RELEASE-2.0.6.md](./RELEASE-2.0.6.md) | the notes for the current release |
