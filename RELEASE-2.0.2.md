# Rome's Drivers 2.0.2 — The upgrade button knows when you own it

> Released 10 December 2026. Download: [Rome-Drivers-2.0.2.exe](./Rome-Drivers-2.0.2.exe)

> SHA-256 `44056d47c019fc513d53c667de36d2637701eceed49ee63bf4726bc39cdf4109`

## Changed

- **With an active key, "Upgrade to Pro" is gone.** The Upgrade page still lists everything a key unlocks and still shows `Licence status: active`, but there is nothing to sell someone who already owns it, so the button is not drawn. Only **Contact romejit** remains.
- **Without a key, nothing moved.** The page looks exactly as it did: licence status `inactive`, and **Upgrade to Pro** sitting there waiting until you buy one.

## Unchanged

- Everything 2.0.1 shipped carries over: the launch update check, the download fix, `update.error`, the whole 2.0.0 feature set.

## Verified

- The check is the same `Pages.Pro(host)` that already gates Game Boost, System Clean and the Pro tools — one definition of "licensed" for the whole app, not a second one.
- Licence `active` on the test machine renders the page with the buy button absent; the same build with no key draws it.
- Channel manifest hash matches the packaged exe byte for byte.
