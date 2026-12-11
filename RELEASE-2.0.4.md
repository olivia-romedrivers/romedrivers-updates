# Rome's Drivers 2.0.4 — Updates install themselves

> Released 10 December 2026. Download: [Rome-Drivers-2.0.4.exe](./Rome-Drivers-2.0.4.exe)

> SHA-256 `9f42e6c7274358c26ae930eed78b21720a58971ad8454658e0aa02b6a8fa0683`

## Changed

- **The app now updates itself.** The launch check no longer just lights a dot: when the manifest advertises a newer build, it downloads it, verifies the SHA-256 against the manifest, hands the file to a swap script and closes so the script can replace it and reopen. No dialog, no button, no waiting for you to notice.
- **A switch to say no.** `Version Update → Keep me current`, on by default. Off, and the check still runs — you get the dot and the button, and install when you choose.
- **One install path.** The manual button and the automatic launch path share `UpdateCenter.Install`, so they cannot drift apart. A failed download leaves its reason in `update.error` and the app keeps running.

## Fixed

- **The swap never completed on any machine with a Git install on PATH.** The updater's wait loop ran `tasklist | find`, and `find.exe` resolved to Git's POSIX `find` instead of `C:\Windows\System32\find.exe`, so the PID comparison never matched and the loop burned its full two-minute ceiling without ever moving the file. The script now uses `%SystemRoot%\System32\find.exe` explicitly, and gives up after 60 poll cycles instead of 120.

## Verified

- 2.0.3 installed 2.0.4 off the live channel in six seconds: downloaded, hash matched, old image moved aside, new image copied in, app relaunched on its own with the new notes.
- A local manifest advertising `9.9.9` drives the same path repeatedly and correctly, confirming there is no special case for a real version number.
- A machine already on the newest build performs no download and shows no dot.
