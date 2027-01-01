<p dir="ltr"><a href="README.md">العربية</a> | <a href="README.en.md">English</a></p>

<div dir="ltr" lang="en">

# MiniSticky Azkaar

Keep azkaar in small floating notes while you work. Click once after each repetition to count down. At zero, the note disappears or advances to the next phrase in the package.

**Private Windows prerelease (v1.0.0-rc.4)** · [Release page](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/tag/v1.0.0-rc.4) · [What's new](RELEASE_NOTES.md)

## Download and install

Use **Windows x64** with a standard user account. This build was tested on Windows 11. Windows 10 still needs validation. Python and Qt are bundled, so you do not need to install either.

Sign in to GitHub with the account that accepted the invitation. Choose a file below or open **Assets** on the release page. GitHub's automatic **Source code** archives contain repository documentation.

- **[Windows Setup](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/download/v1.0.0-rc.4/MiniStickyAzkaar-Windows-x64-Setup.exe)** is the easiest choice for most users. Verify the file, run Setup, follow the prompts and open the app from Start.
- **[Portable ZIP](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/download/v1.0.0-rc.4/MiniStickyAzkaar-windows-amd64.zip)** runs from a folder without installation. Choose **Extract All**, then run `MiniStickyAzkaar.exe` in the extracted folder. Keep all companion files together.

**Already using an earlier version? Follow the upgrade steps below before opening RC4.** Both editions use the same Windows user data by default. Run one copy at a time.

### Verify your download with SHA-256

Download the [checksum file](https://github.com/abdelrahmanabuglala/MiniSticky-Azkaar-Releases/releases/download/v1.0.0-rc.4/SHA256SUMS.txt), open PowerShell in the download folder and run the command for the file you chose.

<div dir="ltr">

```powershell
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-Windows-x64-Setup.exe
Get-FileHash -Algorithm SHA256 .\MiniStickyAzkaar-windows-amd64.zip
```

</div>

Compare the entire **Hash** value with the entry for that filename in `SHA256SUMS.txt`. Letter case does not matter. If the values differ, do not run the file. Download it again from the release page and report any repeated mismatch to the maintainer.

## Upgrade, backup and recovery

1. In your current version, select **Backup** and save the file somewhere private outside the application folder. Keep it with the previous installer.
2. Choose **Exit** from the app's system tray menu. Run Setup over the existing installation or extract the new portable ZIP into a fresh folder.
3. Open the app and check your personal notes, statistics, counters, schedules and settings. Never open an upgraded profile with an older build.

Upgrades from RC1, RC2 and RC3 preserve personal edits, historical statistics, schedules and startup choices. Disabled and deleted reminders stay that way. Unmodified factory packages adopt the new defaults when idle and free of prior progress. You can finish an existing session before switching to the new sequence. Customized packages and earlier selections stay as saved.

**To recover your data**, first save a separate backup of the current state. Choose **Restore** and select a trusted, compatible backup. Check the result before continuing. **Restore defaults** replaces the contents of the selected package after confirmation. Use it only when you want to discard your edits to that package.

## Set up reminders and packages

- Choose **New note**, enter a phrase and set the count. Select weekdays, multiple daily times or a repeat interval that starts when you actually finish.
- Drag a note to reorder it. Right-click for actions and **Zikr details**, or hold **Ctrl** through both clicks of a double-click to edit. Scroll to read long passages.
- Open **Packages** to start a package or create your own. Add, remove or move phrases, edit counts and save. Skipping preserves previous clicks without adding a completion.
- Customize fonts, colors and counter transparency. Choose Arabic or English and a light, dark or emerald theme. **Do Not Disturb** temporarily hides the notes.
- **Statistics** tracks each phrase separately. Only phrases completed at least once in the selected period appear. Use Undo to reverse the last count.

| Package | Entries | Total repetitions |
|---|---:|---:|
| Morning | 28 | 370 |
| Evening | 26 | 269 |
| Wake-up | 4 | 4 |
| Bedtime | 16 | 117 |
| **Total** | **74** | **760** |

The totals describe app defaults. Some counts and timings are organizational choices. Open the phrase details for Arabic references, context and differences of opinion.

Salawat and Istighfar have independent reminders and statistics. By default, Salawat appears when the app opens and returns 15 minutes after completion. Start daily Istighfar manually with a target of 100.

## Startup and daily schedules

Turn **Launch app when I sign in** on or off in Settings or the tray menu. New standard profiles enable it by default. Existing users keep their preference. Each reminder also has its own option to appear when the app opens.

Open **Settings → Daily packages**.

- **Fixed times** use the system clock until you choose a city. The editable defaults are 05:00–12:00 for Morning and 15:00–18:00 for Evening.
- **Calculate locally** uses your selected country, city, calculation method, Asr shadow factor and optional minute offsets. Morning runs from Fajr to solar noon and Evening from Asr to sunset. Check the next activation in the city's local time. The app uses the fixed times for any window whose boundaries are unavailable or invalid.
- **Wake-up** requires **First login** and Windows startup. It starts at the first sign-in that launches the app each local day. Opening the app manually does not trigger it.
- **Bedtime** starts manually unless you enable its schedule. Its default window runs from 22:00 to midnight.

Each package starts automatically at most once per local day. Scheduling windows include the start time and exclude the end time. Launching or resuming within a window catches up a missed start. After the window closes, you can finish an active session, but a missed session will not start. Use **Resume** for a hidden package. Daily windows take priority. Editing a package's own schedule switches it to separate reminders.

## Privacy and offline use

After download, the app works entirely offline, including city lookup, calculations and Arabic references. It does not detect your location, send telemetry or check for updates. Data stays on your device. Backups include private history. Use **Export package** to share just the package name, phrases and counts.

For a separate trial, open PowerShell beside the portable executable and use a new writable directory.

<div dir="ltr">

```powershell
.\MiniStickyAzkaar.exe --data-dir .\trial-profile
```

</div>

This isolates the trial data and disables login triggers and startup changes for that session.

## Troubleshooting and frequently asked questions

**Why isn't a reminder visible?** Check Do Not Disturb, weekdays, city and next activation. The package may have already started today, or a note may be waiting for screen space.

**Why does the app keep running after I close the window?** It normally stays in the system tray so reminders can continue. Use its icon to reopen it or choose **Exit** to stop it.

**What if I can't download the app or Windows blocks it?** Confirm you accepted the invitation and selected the correct GitHub account. This build is unsigned. Keep security protections enabled and contact the maintainer if the block persists.

**Should I reinstall if my data seems to be missing?** Stop editing and check your Windows account and whether you launched a trial profile. Keep the backup and ask for help before replacing any data.

## Limitations and feedback

Occasional disk waits can delay clicks. Memory use increased under stress, especially at 150% scaling. Solar calculations are approximate. Actual sign-in, sleep and resume, mixed-DPI monitors, a clean computer without Python, Windows 10, macOS and Ubuntu still need validation. Extended daily use, independent scholarly review, digital signing and public release approval remain pending.

Try the [daily-use checklist](DAILY-USE.md) for 7–14 days. Send feedback privately to the person who invited you. Include the app and Windows versions, language, display scale, reproduction steps, expected behavior and actual result. Redact screenshots and keep your backup private.

[Third-party notices](THIRD_PARTY_NOTICES.md) · [License files](licenses/)

</div>
