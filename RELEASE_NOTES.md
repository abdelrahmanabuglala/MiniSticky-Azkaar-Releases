# MiniSticky Azkaar v1.0.0-rc.3

**Unsigned private prerelease for invited Windows x64 testers.** Public v1.0 has not been released.

## Install or upgrade

Download **MiniStickyAzkaar-Windows-x64-Setup.exe** for a per-user install or extract the entire **MiniStickyAzkaar-windows-amd64.zip** for portable use. Both include Python and Qt. Back up existing data and exit the current application from the tray before upgrading. Keep Windows security protections enabled. If blocked, contact the maintainer.

## Changes for testers

- Morning, evening, wake-up and bedtime packages now include optional selections and alternate wordings. Restore defaults with confirmation. Right-click for Arabic references, count information and scholarly disagreements.
- Package position and skip are available on floating notes. Partial clicks count. A skipped entry adds no completion.
- Salawat starts automatically and repeats 15 minutes after completion. The interval is a preference. Daily Istighfar is manual by default.
- Existing customized packages and statistics are preserved. Untouched selections move the last two verses of Al-Baqarah to bedtime for nighttime recitation. The evening protection count of three follows a disputed report documented in the Arabic review.
- The manager minimizes to the taskbar. The Arabic text and Statistics windows fit short displays more comfortably.

## Validation and limitations

Windows 11 testing included 92 regression tests per configuration, two concurrent two-hour Windows runs at 100% and 150%, real reminder timing, disposable installer upgrades from rc.1 and rc.2, and an in-place rc.1 upgrade. Windows 10, mixed-DPI hardware, sign-in, macOS and Ubuntu need further validation. Independent scholarly review is pending. Try the [7–14 day checklist](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/blob/v1.0.0-rc.3/DAILY-USE.md).

## Verify the download

Compare the result for your download with the attached **SHA256SUMS.txt**.

```powershell
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-Windows-x64-Setup.exe
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-windows-amd64.zip
```

[Installation guide](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases#readme) · [Third-party notices and licenses](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/blob/v1.0.0-rc.3/THIRD_PARTY_NOTICES.md) · [Previous rc.1 release](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/tag/v1.0.0-rc.1)
