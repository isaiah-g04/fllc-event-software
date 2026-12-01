# FLL Event Control

Run your FIRST LEGO League Challenge event from one laptop. Volunteers use browser pages on the event network for scoring, queueing, announcing, and displays.

**This repository contains public downloads and documentation. Application source is maintained privately.**

## Download

| Platform | Download | Status |
| --- | --- | --- |
| Windows 10/11, Intel/AMD 64-bit | [Download Windows ZIP](https://github.com/isaiah-g04/fllc-event-software/releases/download/v2.9.1/FLL-Event-Control-2.9.1-Windows.zip) | Stable 2.9.1 |
| Mac with Apple Silicon (M-series) | [Download Apple Silicon DMG](https://github.com/isaiah-g04/fllc-event-software/releases/download/v2.10.0-beta.1/FLL-Event-Control-2.10.0-beta.1-mac-arm64.dmg) | Preview · macOS 13+ |
| Mac with Intel processor | [Download Intel DMG](https://github.com/isaiah-g04/fllc-event-software/releases/download/v2.10.0-beta.1/FLL-Event-Control-2.10.0-beta.1-mac-x64.dmg) | Preview · macOS 13+ |

[All releases and release notes](https://github.com/isaiah-g04/fllc-event-software/releases)

**Download the application asset, not GitHub's “Source code” ZIP.** The source ZIP contains these documentation files, not the runnable application. Event operators do not need Node.js or a terminal.

Mac users: follow [Mac setup](docs/MAC-SETUP.md). Initial Mac previews are not notarized by Apple and may need per-app macOS or school IT approval before opening.

## Start an event

1. Download and extract the Windows ZIP into an ordinary folder.
2. Double-click **FLL Event Control V2.exe**. Keep the guides beside it if you want them handy; the EXE runs independently.
3. Choose **Create Event**, or open an existing event from **Select Event**.
4. Import teams, generate or import a schedule, and review the preview before applying it.
5. Choose **Connect devices & PINs**. Connect volunteer devices to the same event network and give each volunteer the appropriate role PIN.
6. Rehearse scoring, score approval, printing, displays, audio, and backup before using it with teams.

Keep the host laptop awake, plugged in, and connected. Use **Close app** and complete its backup process at the end of the day.

## A look inside

Screenshots below use demonstration teams and disposable rehearsal events.

### Keep tournaments separate

Prepare Saturday and Sunday ahead of time. Each event has its own roster, schedules, role PINs, submissions, and backups.

![Select Event with demonstration Saturday and Sunday tournaments](images/event-selector.png)

### Plan and adjust the day

Generate robot and judging schedules, review conflicts, run simultaneous station pairs, and move or swap teams without rebuilding the whole event. Four-team matches share one match clock.

![Schedule generator configured for a demonstration 48-team event](images/match-schedule.png)

### Let teams check their information

Print Code 128 team cards and connect a USB keyboard scanner to a kiosk. Teams can see schedules and published mission scores without joining the event Wi-Fi on their own devices. The kiosk returns to scanning after 30 seconds of inactivity.

![Team kiosk waiting for a team barcode](images/team-kiosk.png)

## Features

- **Events:** Select Event, Create Event, independent event storage, and portable backup/import.
- **Scheduling:** robot and judging schedules, alternating or simultaneous stations, blocked schedules, variable match spacing, team moves, robot swaps, and judging swaps.
- **Scoring:** season-specific referee forms, signed submissions, pending/approved review, audited corrections, and published rankings.
- **Operations:** announcer clock, referee readiness, station queueing, and local status displays.
- **Production:** game-specific timer and awards overlays, recorded match sounds, and optional OBS scene switching.
- **Printing:** team schedules two per page, master and station schedules, judging schedules, color day grids, barcode cards, and season-specific pit/cafeteria signs.
- **Judges workbook:** reviewed BIOGLOW roster/robot-score/GP handoff into the supported official workbook, preserving judges' existing entries.

Digital judging rubrics and deliberation are not currently part of the released application. Judges continue using their established judging process and supported workbook handoff.

## Guides

- [Operator guide](docs/USER-GUIDE.md) · [Printable PDF](docs/README.pdf)
- [AV and OBS setup](docs/AV-SETUP.md) · [Printable PDF](docs/AV-SETUP.pdf)
- [Mac preview and compatibility](docs/MAC-SETUP.md)
- [Report a problem](https://github.com/isaiah-g04/fllc-event-software/issues)

## Updates and event data

Finish uploads, export a backup, and close the application before replacing it. Replacing the application preserves events saved under the same operating-system account. To move an event to another computer, export and import a portable backup; copying the application alone does not transfer event data.

An event runs locally and does not require GitHub or internet access for core event operations. Internet is needed for downloading releases and optional remote/phone-alert services. OBS and Excel are separate applications where used.

## Reporting issues

Include the application version, Windows/macOS version, the page or action involved, and steps to reproduce the issue. Use a rehearsal event where possible. Do not upload event backups, role PINs, student initials, referee notes, OBS passwords, or private judging material to public issues.

## Project status

Windows 2.9.1 is the current stable release. Native Intel and Apple Silicon Mac previews (2.10.0-beta.1) have passed 105 automated tests and packaged-app checks on their matching Mac build hosts. They require macOS 13 or later and are not notarized. Rehearse on the actual event equipment before event use. New releases include their own change notes and SHA-256 checksums.

This is independently developed event software, not an official FIRST or LEGO product. FIRST and LEGO names and season artwork belong to their respective owners. Rehearse the actual event equipment and have event officials verify season scoring and judging procedures before tournament use.
