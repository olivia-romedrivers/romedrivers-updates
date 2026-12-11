# Rome's Drivers 2.0.6 — Smooth scan, Update counts only

## Scan

- The dial no longer freezes. Windows Update and the catalogue steps creep forward with
  live progress, so a stage that takes seconds reads as working instead of stuck.
- The needle only ever moves forward. A late report from a stage that already ended can
  never drag it backwards.
- Scan is the only button that walks the machine. Opening the app, or paging to Update,
  reads the last scan instead of quietly starting a pass.

## Update

- **Update** no longer scans. It shows what the last scan found.
- The Update slot now carries a count pill of every driver with an update, exactly like
  the mock-up.
- No more "All drivers are up-to-date" on a machine that was never read.

## Staying current without a restart

- A newer build pins an **Update now** strip above the logo, posts an *Update available*
  notice on the rail and offers the dialog, on a window that is already open.
- The channel is polled every fifteen minutes in-session.

## Housekeeping

- Last scan time is read from the state the app is holding, not from a stale pref.
- Tick thread cannot take the sweep down with it, and the sweep still completes.
