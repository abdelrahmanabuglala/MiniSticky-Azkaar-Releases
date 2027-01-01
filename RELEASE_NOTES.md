# MiniSticky Azkaar v1.0.0-rc.4

**Unsigned private prerelease for invited Windows x64 testers.** Public v1.0 has not been released.

## Install or upgrade

Download **MiniStickyAzkaar-Windows-x64-Setup.exe** for a per-user install or extract the entire **MiniStickyAzkaar-windows-amd64.zip** for portable use. Both include Python and Qt. Back up existing data and exit the current application from the tray before upgrading. Keep Windows security protections enabled. If blocked, contact the maintainer.

## Changes for testers

- Four editable packages include 74 entries with a combined counter target of 760. Arabic evidence and caveats are available offline. Skipping preserves existing clicks. Salawat and Istighfar remain independent.
- **Settings → Daily packages** offers fixed windows or local calculations using bundled cities and time-zone rules. Select a city for Fajr to solar noon and Asr to sunset. First-login Wake-up depends on Windows startup. Bedtime remains manual by default.
- Unmodified idle presets migrate automatically. Existing progress, edited packages, schedules, statistics and startup choices are preserved. Keep the old backup for rollback. Avoid opening an upgraded profile in an older version.
- Each click saves synchronously with compact encoding and atomic replacement. Median click time during eight-hour trials was about 5.8 ms. Occasional disk waits can still delay clicks.

## Validation and limitations

Windows 11 x64 passed 108 tests per configuration, GUI checks at 100%, 125% and 150%, and upgrades from RC1–RC3. Two eight-hour runs completed count and reload checks. The launcher missed their numeric exit codes. Short repeats passed with exit zero. Memory increased during stress testing, particularly at 150%. Watch for changes during normal use.

Physical login and sleep transitions, mixed-DPI displays, a clean host without Python, Windows 10, macOS and Ubuntu still need testing. Solar times are approximate. Independent scholarly review is pending. Try the [7–14 day checklist](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/blob/v1.0.0-rc.4/DAILY-USE.md).

## Verify the download

Compare the result for your download with the attached **SHA256SUMS.txt**.

```powershell
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-Windows-x64-Setup.exe
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-windows-amd64.zip
```

[Installation guide](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases#readme) · [Third-party notices and licenses](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/blob/v1.0.0-rc.4/THIRD_PARTY_NOTICES.md) · [Previous rc.3 release](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/tag/v1.0.0-rc.3)
