# MiniSticky Azkaar

**Private Windows preview · v1.0.0-rc.3 · English and العربية**

MiniSticky Azkaar keeps short reminders visible while you work. Click a floating note to count down. The note disappears at zero and returns according to your schedule. Your notes and progress stay on your computer.

[**Download the Windows release**](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/tag/v1.0.0-rc.3) · [Release notes](RELEASE_NOTES.md) · [Checksums](SHA256SUMS.txt)

## What's new in rc.3

- Four editable packages cover morning (16), evening (15), waking (3) and bedtime (14). The editor offers optional selections and alternative wordings. Only the chosen alternative is used.
- Right-click a package note to skip the current entry or read the Arabic evidence offline. The fraction shows position. Skipping keeps clicks already made. Confirm **Restore defaults** only when you want to replace the package's customized contents.
- Salawat appears automatically at first launch and returns 15 minutes after completion. Finishing late moves the next reminder. A restart preserves unfinished counts and future deadlines. This interval is an editable app preference. Daily Istighfar starts hidden with a target of 100.
- To stop automatic Salawat, clear **Show this zikr when the app opens**, set repeat to zero and remove any daily times. Hide the current note if needed. Deleting the reminder persists. Windows login startup remains a separate choice.
- The manager can minimize to the taskbar while reminders continue. Scroll through long Arabic passages. Use the [daily-use checklist](DAILY-USE.md) for 7–14 days and share feedback privately.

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
- Internet access for downloading and opening external references. Counting, schedules, backups and statistics work offline.

## Install or upgrade

1. If you already use MiniSticky, save a **Backup** and choose **Exit** from the tray menu.
2. Download the Setup file. This private candidate is unsigned. Keep Windows security protections enabled. If Windows blocks it, contact the person who invited you.
3. Run Setup and follow the prompts. Open **MiniSticky Azkaar** from Start.

Upgrades from rc.1 and rc.2 keep existing settings, schedules and history. Unmodified package selections are updated. Edited packages retain their saved contents. Avoid opening an upgraded profile with an older build.

For the portable edition, use **Extract All** and open `MiniStickyAzkaar.exe` inside the extracted folder. Keep the companion files together. Both editions use the same Windows profile by default. Run one copy at a time.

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
