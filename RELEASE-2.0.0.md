# Rome's Drivers 2.0.0 - Everything it does, in one place

Released 10 December 2026. The first full list of everything that ships in this build.

## What it does


## How it updates

- The app reads `update.json` from [the channel](https://github.com/olivia-romedrivers/romedrivers-updates) on every launch.
- A newer build shows a dot on **Upgrade** and offers **Update now**.
- The download is checked against the SHA-256 in the manifest before anything is swapped.
- The old exe is kept as a fallback, and the app reopens on the new build.
- **What's New** opens once with these notes, then they stay under Version history forever.

## Install

1. Run `Rome's Drivers.exe`. Windows asks for Steam and Battle.net style admin rights when it needs them.
2. Scan is free. A key unlocks the rest; keys are bound to the PC that activates them.
3. Contact romejit on Discord for a key or support.

## Verified before release

- Every page loads: Scan, Update, Boost, Hardware, Tools, Upgrade, Settings.
- Licence state reads Active on a real signed key; the key generator and the owner panel share the same signing secret as the app.
- Published exe hash matches the manifest byte for byte.
- `/version` and `/clean` return cleanly for scripting.