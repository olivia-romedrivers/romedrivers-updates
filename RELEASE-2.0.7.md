# Rome's Drivers 2.0.7

**Selection that tells the truth, and a cleaner that actually clears**

Released 11 December 2026.

## Update

- Ticking one driver now reads **Update 1** on the bar, with the count in the badge. Ticking none reads **Select items**, and the button says so instead of installing everything.
- The tick boxes repaint the moment you tick or untick them.
- The bar opens on the true count of what is ticked, not on every offer on the page.
- **Install All** only ever installs the drivers you ticked.

## System Clean

- The scan now reaches temp files in `AppData` and `ProgramData`, stale Windows Update downloads, shader caches for NVIDIA, AMD and Intel, thumbnails, WER crash reports, live kernel dumps and CBS logs.
- The folder walk is four times deeper, so large caches are counted in full instead of stopping short.
- The same folder is never counted twice.
- **Clean Now** re-measures afterwards and reports what actually left the disk.
- A folder that could not be deleted on the first pass is emptied and deleted on the second.
- A dismissed administrator prompt no longer reports a clean it did not do.
- On the test machine the sweep now finds 4.0 GB where 2.0.6 found 3 MB.

## Compatibility

No settings change. Everything from 2.0.6 keeps working; the update installs in place.
