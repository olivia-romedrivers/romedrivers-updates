# Rome's Drivers 2.0.0 - Everything it does, in one place

The first full list of everything that ships in this build.

## What it does

- **Scan** - reads every device on the machine and shows the drivers behind it
- **Scan** - auto-checks on a schedule you pick, and again on every launch
- **Scan** - gives a plain count of what is old, missing or has a problem
- **Update** - queries Windows Update and the driver catalogue for every device
- **Update All** - installs every update it finds in one click
- **Update** - installs any version, older or newer, not just the latest
- **Update** - Filter and Check Again, plus a full run log while it works
- **Restore point** - offered before driver work, so a bad update is reversible
- **Driver History** - every change, by date, with the old and new version
- **Driver Recovery** - rolls a device back to the package it had before
- **Driver Backup & Restore** - exports the whole driver store, restores it after a reinstall
- **Back Up Drivers** - writes every third-party package to a folder you choose
- **Restore From Backup** - replays that folder onto this machine
- **Driver Uninstall** - removes a device and offers a restart when it is needed
- **Offline Scan** - finds drivers sitting in folders or in a backup, without a network
- **Game Boost** - raises game priority, trims background load, scans game dependencies
- **System Clean** - clears temp files, caches and leftovers, safely and selectively
- **Hidden Devices** - brings sleeping drivers back, and hides them again
- **Hardware** - Overview, CPU, Motherboard, Memory and Graphics, read live
- **Hardware** - Save asâ€¦ exports the whole report, CSV gives the device list
- **Hardware** - one click through to NVIDIA, AMD and the Windows catalogue
- **Export CSV** - every device with driver version, date and state
- **Licence** - 7-day trial, then a key that is bound to this PC
- **Licence** - keys are lifetime, a year, a month or a custom date
- **Owner** - revoke, ban or temporarily disable a key or a whole PC
- **Owner** - a banned PC sees a full-screen notice, and a running app notices within seconds
- **Owner** - signed block list, so a hand-edited list is refused
- **Settings** - Theme, Language, Text size, Accent colour
- **Settings** - Scan & Update timings, Scan & Update preview window, Scan & Update on close
- **Settings** - Internet Connection with proxy modes, address, port and a test button
- **Settings** - run automatically, always as administrator, open at start
- **Settings** - closing the window asks, exits, or minimises to the system tray
- **Version Update** - shows the channel state and installs in place
- **Version Update** - patch notes for every release, kept forever under Full history
- **Updater** - silent check on launch, a dot on Upgrade when a build is waiting
- **Updater** - verifies SHA-256 before it swaps, keeps the old exe as a fallback
- **Updater** - one click swaps the exe and reopens the app on the new build
- **What's New** - opens itself once after an update, then files the notes away
- **/version and /clean** - quiet switches for scripting and scheduled cleanups
- **Everything local** - no account, no telemetry, nothing sent anywhere but an update check and an optional block list

## How it updates

- The app reads update.json from the channel on every launch.
- A newer build shows a dot on Upgrade and offers Update now.
- The download is checked against the SHA-256 in the manifest before anything is swapped.
- The old exe is kept as a fallback, and the app reopens on the new build.
- What's New opens once with these notes, then they stay under Version history forever.

## Install

1. Run Rome's Drivers.exe.
2. Scan is free. A key unlocks the rest, and keys are bound to the PC that activates them.
3. Contact romejit on Discord for a key or support.

## Verified before release

- Every page loads: Scan, Update, Boost, Hardware, Tools, Upgrade, Settings.
- Licence reads Active on a real signed key; the key generator and the owner panel share the app's signing secret.
- Published exe hash matches the manifest byte for byte.
- /version and /clean return cleanly for scripting.