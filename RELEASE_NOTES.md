# MiniSticky Azkaar v1.0.0-rc.1

Private Windows x64 release candidate for daily-use feedback.

## Download

Use **MiniStickyAzkaar-Windows-x64-Setup.exe** for the standard install or extract **MiniStickyAzkaar-windows-amd64.zip** in full. Back up existing notes and exit any running copy before switching versions. Both builds are unsigned.

## Changes since the beta

- Holding Ctrl through both clicks opens Edit. Changing modifiers during a counting burst no longer opens it unexpectedly.
- Package editing keeps history for unchanged phrases. The package editor now hides actions that cannot apply to a package.
- Oversized notes can be scrolled without changing the count. Partial clicks avoid recalculating the full stack.
- The app retries failed saves and warns about pending changes. Restore keeps separate safety backups.
- The Windows installer supports per-user installation. The isolated upgrade and uninstall checks preserved test profiles and backups.

## Testing scope

The Windows 11 test suite passed at 100% and 150% Qt scaling. A two-hour candidate run completed 7,200 clicks and 120 reminder groups. Memory growth slowed but did not completely stop. Real sleep/wake, physical mixed-DPI screens, Windows 10 and actual sign-in behavior still need wider testing.

## Verify the download

In PowerShell, run the command for your download from its folder and compare the SHA-256 value with `SHA256SUMS.txt`.

```powershell
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-Windows-x64-Setup.exe
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-windows-amd64.zip
```

[Installation guide](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases#readme) · [Third-party notices](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/blob/v1.0.0-rc.1/THIRD_PARTY_NOTICES.md)
