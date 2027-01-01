# MiniSticky Azkaar

**Private Windows preview · v1.0.0-rc.4 · English and العربية**

MiniSticky Azkaar keeps short reminders visible while you work. Click a floating note to count down. The note disappears at zero and returns according to your schedule. Your notes and progress stay on your computer.

[**Download the Windows release**](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/tag/v1.0.0-rc.4) · [Release notes](RELEASE_NOTES.md) · [Checksums](SHA256SUMS.txt)

## What's new in RC4

| Editable package | Entries | Counter total |
|---|---:|---:|
| Morning | 28 | 370 |
| Evening | 26 | 269 |
| Wake-up | 4 | 4 |
| Bedtime | 16 | 117 |

The 74 entries and 760 repetitions describe the app defaults. Some counts and timings are organizational choices. Right-click **Zikr details** for Arabic sources, context and caveats. All entries are included. You can edit, move, add, remove or skip a phrase. Skipping keeps your clicks and adds no completion.

The separate Salawat note returns 15 minutes after completion by default. Daily Istighfar has an independent manual target of 100. Both have separate histories.

## Schedule daily packages offline

1. Open **Settings → Daily packages**. Without a city, the app uses the local system clock and editable windows of 05:00–12:00 for Morning and 15:00–18:00 for Evening.
2. Select your country and city, then choose **Calculate locally**. The app uses bundled coordinates and time-zone rules. Morning runs from Fajr to solar noon and Evening from Asr to sunset. Check the next activation, calculation method, Asr shadow factor and offsets against local practice. Estimates use approximate city coordinates. Missing or invalid boundaries fall back to the fixed window. Choose **Fixed times** to use your own times throughout.
3. Enable **First login** and Windows sign-in startup for Wake-up. A new standard profile registers startup by default. Existing preferences are preserved. An ordinary manual launch does not trigger Wake-up. Bedtime is manual unless enabled, with a default window from 22:00 to midnight.

Each daily package starts at most once per local date. Opening or resuming inside a window catches up a missed start. The end time is excluded. A missed window stays closed. Unfinished active sessions can continue after cutoff. Use **Resume** for hidden sessions. Daily windows take priority over the package's separate reminders. Editing an individual schedule switches to that schedule.

## Choose a download

Sign in with the GitHub account that accepted the invitation. Open the release above and expand **Assets**.

| File | Choose this if… |
| --- | --- |
| **MiniStickyAzkaar-Windows-x64-Setup.exe** | You want a standard installation and a Start menu shortcut. Recommended for most people. |
| **MiniStickyAzkaar-windows-amd64.zip** | You prefer to run the app from a folder without installing it. |
| SHA256SUMS.txt | You want to compare the downloaded files with their recorded hashes. |

GitHub’s automatic source archives contain the documentation for this page. Choose the Setup file or the portable ZIP to run the app.

## System requirements

- Windows x64. Tested on Windows 11. Windows 10 needs further testing. This release includes Windows downloads only. Native macOS and Ubuntu validation is pending.
- A normal Windows user account. Python and Qt are bundled.
- Internet access is needed only to download the files. The app works entirely offline, including calculations, city lookup and Arabic references. It has no telemetry, automatic updates or location detection.

## Install or upgrade

1. If you already use MiniSticky, save a **Backup** and choose **Exit** from the tray menu.
2. Download the Setup file. This private candidate is unsigned. Keep Windows security protections enabled. If Windows blocks it, contact the person who invited you.
3. Run Setup and follow the prompts. Open **MiniSticky Azkaar** from Start.

Upgrades from RC1–RC3 preserve preferences, schedules, history, disabled reminders and personal edits. Idle, untouched packages adopt the new defaults. Earlier sessions with progress can finish first. Customized packages and old selections stay as saved. Confirm **Restore defaults** only if you want to replace the selected package's contents. Avoid opening an upgraded profile with an older build.

For the portable edition, use **Extract All** and open `MiniStickyAzkaar.exe` inside the extracted folder. Keep the companion files together. Both editions use the same Windows profile by default. Run one copy at a time.

For a separate trial, open PowerShell in the extracted application folder and run `.\MiniStickyAzkaar.exe --data-dir .\trial-profile` using a fresh writable directory. This disables login triggers and startup changes. Check [daily use](DAILY-USE.md) for suggested scenarios.

## First steps

- Choose **New note** to enter a phrase and a count. Set daily times, weekdays or a repeat interval measured from completion.
- Click to count, drag to reorder, and right-click for actions. Hold **Ctrl** through both clicks of a double-click to edit. Scroll when the text extends beyond the note.
- Open **Packages** to start or edit Morning, Evening, Wake-up or Bedtime azkaar, or make a sequence of your own.
- Change language, theme, note colors, fonts and counter transparency. Use **Do Not Disturb** to pause visible reminders.
- Open **Statistics** to see completion history by phrase. Closing the manager normally leaves reminders running in the system tray.

## Privacy and feedback

Windows stores local data in `%APPDATA%\MiniStickyAzkaar`. Backups include private history. Use **Export package** to share only a package name, phrases and counts.

Please keep this candidate within the invited group. For a bug report, include your Windows version, display scale, what you tried and what happened. Remove private information from screenshots and keep your backup private.

## Review and licenses

This is an unsigned private testing candidate. Public v1.0 approval is pending. The Arabic reports in the download record sources, differences in wording and disputed counts. The evening protection count follows Tirmidhi 3604. Scholarly certification remains outstanding. Please keep the application and the reports within the invited group.

See [third-party notices](THIRD_PARTY_NOTICES.md) for bundled software credits. See the [license files](licenses/) for the bundled components.
