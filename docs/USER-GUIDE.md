# FLL Event Control · Launchpad

## Windows release 2.9.1

Run your FIRST LEGO League Challenge event from a Windows laptop. The executable bundles the local server, volunteer webpages, scheduling, scoring, displays, match recordings, and the supported judges workbook template.

## Quick start

1. Copy this folder to the Windows account that will run the event.
2. Double-click **FLL Event Control V2.exe**.
3. On **Select Event**, choose **Create Event**, or open an existing tournament.
4. Import your teams, generate and review the schedule, and print your documents.
5. Choose **Connect devices & PINs** and connect volunteer devices to the event network.
6. Rehearse a match, student sign-off, final submission, score approval, and backup.

All application runtime components are bundled. Setup uses the desktop window and browser pages. For production video, speakers, OBS, and dedicated screens, read [AV-SETUP.md](AV-SETUP.md).

## Package contents

| File                     | Purpose                                                    |
| ------------------------ | ---------------------------------------------------------- |
| FLL Event Control V2.exe | Desktop app and local event server                         |
| README.md                | Installation, event operation, backup, and troubleshooting |
| AV-SETUP.md              | OBS, sounds, displays, sponsors, and production checklists |

## Equipment

- Windows 10 or 11 x64 laptop or desktop with a charger.
- A local network connecting the host, volunteer devices, and any separate AV computer.
- Browser-equipped tablets or computers for event volunteers.
- A printer for paper schedules and team barcode cards.
- Microsoft Excel for the supported official judges workbook handoff.
- OBS on the AV computer when using the production overlay and game sounds.

Local schedules, scoring, rankings, uploaded sponsor images, and OBS graphics work over the local network. Optional locked-phone notifications and internet livestreaming require internet access.

The app supports the offered **2026–2027 BIOGLOW** and **2025–2026 UNEARTHED** robot-game seasons. The official judges workbook integration supports BIOGLOW. Confirm your season and scoring with event officials during rehearsal.

## First launch

1. Open the EXE from an ordinary extracted folder.
2. This build is unsigned, so Windows may show SmartScreen. Verify the source of your copy before choosing the Windows option to run it. A school-managed computer may require IT approval.
3. If Windows prompts for network access, allow the application on the trusted private event network.
4. Select or create the tournament you intend to operate.
5. Keep the host plugged in and awake. Check Windows sleep and lid settings, the clock, and the time zone.

The host administration page signs in automatically. The desktop toolbar includes **Select Event**, **Event**, **Phone alerts**, **Connect devices & PINs**, **Event data**, **Backups**, and **Close app**.

Schedule times follow each viewing device's local time zone. Check the time zone on volunteer devices as well as the host.

## Events and rehearsals

### Create Event

Enter an event name, date, season, table-station count, and optional location. Choose **Create & open event**.

Each station contains fields A and B. For two stations and four total fields, enter **2**. A paired match normally contains one team per field. Odd team counts can produce a single-team match.

### Prepare multiple tournaments

Create separate entries for Saturday and Sunday. Give them clear names and dates. Each event has its own roster, schedules, scores, settings, PINs, phone-alert enrollment, and backups.

Use **Select Event** to switch. Check the event banner before editing. **Return to active event** resumes the currently running event from the selector.

Opening another event saves a backup and stops the current event server. Pause the timer and finish tablet uploads first. Check disconnected tablets directly because they may hold uploads the host has yet to receive. Devices must sign into the selected event using its PINs.

The app opens the library on each launch. Choose the tournament you want to resume.

Create a clearly named rehearsal event for test rosters, audio checks, and sample scores. Any submitted scoresheet locks schedule replacement, including a submission awaiting approval.

## Connect devices and distribute PINs

1. Connect the host and volunteer devices to the event network.
2. Choose **Connect devices & PINs**.
3. Choose the host address belonging to that network.
4. Open the address on a volunteer device or scan its QR code.
5. Choose the volunteer's role and enter that role's PIN.

An example host address is `http://192.168.1.50:3000`. Use the exact address and port displayed by the app. On another device, `localhost` and `127.0.0.1` refer to that device itself. Tablets and a separate AV computer use the host's LAN address.

Guest Wi-Fi with client isolation can block device-to-device traffic. Coordinate with the venue network contact. A stable wired host connection is helpful when available. Recheck the address after changing networks.

| Role               | Main responsibilities                                                                 |
| ------------------ | ------------------------------------------------------------------------------------- |
| Administrator      | Setup, teams, scheduling, documents, settings, health, exports, and operational pages |
| Referee            | Mission outcomes, equipment readiness, student sign-off, GP, flags, and corrections   |
| Head referee       | Uses the referee role for readiness alerts and acknowledgment                         |
| Scorekeeper        | Reviews submissions and approves publication                                          |
| Queueing volunteer | Views upcoming teams and readiness at a selected station                              |
| Announcer          | Loads matches, controls the clock, and advances the running order                     |
| Read-only display  | Pit rankings, station timers, and OBS overlay                                         |

PINs are shared role credentials for an event and persist between launches. Imported events receive fresh PINs. Keep the administrator PIN with responsible operators.

Normal browser tabs often share sign-in cookies. Use separate browser profiles, different browsers, or an additional private session to rehearse multiple roles. OBS signs in through its own browser session.

## Roster and scheduling

### Import teams

Open **Teams**, select a CSV file or paste CSV text, and save the roster. A minimal CSV follows.

```csv
number,name
10001,Brick by Brick
10002,Circuit Breakers
10003,"Bricks, Bots and Beyond"
```

Check team numbers, names, and the total count. Export a roster copy. Finalize the roster before scheduling because scheduled matches lock roster replacement.

### Station colors

Use **Event settings** to choose station and A/B field colors. Match the physical labels so volunteers and announcers use consistent assignments.

### Generate a schedule

On **Match schedule**, review these controls before generating.

- **First match** sets the date and start time.
- **Rounds per team** sets ranked rounds.
- **Slot length (minutes)** sets the initial interval between match starts.
- **Minimum team turnaround (minutes)** sets the minimum recovery interval for the same team.
- **Add a separate unranked practice round** adds one practice run per team. Its score is recorded and excluded from standings. With the toggle off, every generated round counts, so include any extra counted match in the rounds value.
- **Include lunch break** reserves the configured lunch interval.
- **Include judging schedule** creates one judging appointment per team using the room count, session duration, start time, and travel buffer.

### Morning and afternoon spacing

For 12-minute morning slots and 8-minute afternoon slots, set **Slot length** to **12**. Choose **Add spacing change**, set the afternoon date/time under **Starting at**, and enter **8** under **Minutes between matches**. Additional rows support further changes.

Slot spacing controls match-start cadence. Team turnaround controls how soon the same team can run again. Judging travel and team constraints can create idle slots.

Review every pairing, station, lunch boundary, judging appointment, and the finish time before printing. Judging can extend later to accommodate conflicts. Once a scoresheet is submitted, schedule replacement is locked to preserve its match references. Use the move/swap controls for permitted live adjustments.

## Simultaneous station groups and blocked scheduling

For a 48-team event, create the event with **4 stations**. Import the roster in the intended pit order. Positions 1-24 and 25-48 refer to roster order, while each team's actual team number remains its identity.

1. Open **Match schedule** and choose **Use two alternating station pairs**.
2. Check the roster ranges and assigned station checkboxes. The first group uses stations 1 and 2 on odd matches. The second uses stations 3 and 4 on even matches.
3. Each numbered match loads four teams simultaneously, one per A/B field on its two stations, under the shared clock. The groups share the event-wide rankings and judging export.
4. With four total runs, every team visits each of its four physical fields once. Other run counts distribute visits across those fields before repeating. A separate practice run participates in this rotation.
5. Choose **Preview and validate schedule**, review the assignments, and choose **Apply previewed schedule**. Preview leaves the current event schedule intact. A failed validation leaves the saved schedule intact.

The group setup appears in the administrator's schedule controls. Volunteer pages and printed schedules identify teams, matches, stations, and fields. Once matches exist, creation and import controls appear below the current schedules. Move/swap controls remain near the top and keep robot runs within their assigned station group and odd/even sequence.

For a 24-team event running four teams simultaneously, create **2 stations** and choose **Use all stations simultaneously**. **Use single-station matches** retains the two-team alternating-station workflow.

### Load and edit the Holt block pattern

1. Configure the station group or groups first. The Holt preset supports one or two groups, each with up to 24 teams and two stations.
2. Set **First match** to the event date. Set **Rounds per team** to **4**, or **3** with the separate practice option enabled, for four total runs.
3. Enable judging before loading the preset if judging appointments are required.
4. Choose **Timed activity blocks**, then **Load Holt 24-team block pattern**.
5. Review each block's station group, first/last positions within that group, activity, start, robot round, and match spacing. Judging rows also specify duration, first room, and room count. Add or remove activity blocks as needed.
6. Review the lunch interval, team turnaround, and judging travel buffer. Preview checks complete run coverage, judging coverage when enabled, team conflicts, simultaneous stations, the shared clock, room overlap, and lunch.
7. Preview, inspect the matches and judging sessions, then apply the schedule.

The preset follows the supplied Holt activity-block order, with eight-team robot batches, judging batches, lunch from 12:25 to 1:10, and gaps for breaks. It uses a 10-minute shared-clock cadence for the first round and a 5-minute cadence for later blocks. For two station groups, each group's own matches are twice that interval apart. The block's spacing box controls spacing within that group.

Preset defaults use four judging rooms per station group, 45-minute judging appointments, a 5-minute travel buffer, and a 15-minute minimum team turnaround. A 48-team preset therefore uses rooms 1-8. Review these editable values against the event's staffing and rooms before applying. Every block start is fixed. Conflicts produce a validation error so the affected times can be adjusted.

**Print color day schedule** on **Match schedule** or **Documents** prints the colored team-by-time grid described below. Robot blocks span the actual 2:30 run. Existing master, station, and two-per-page team printouts remain available.

### Rehearse version 2.9.1 before the next event

Create a separate rehearsal event with four stations and a 48-team roster. Follow the station-pair and Holt steps above, then check these items.

- The preview contains 192 team runs, 48 match numbers, and 48 judging appointments when four total runs and judging are enabled.
- Odd matches contain teams from roster positions 1-24 on stations 1 and 2. Even matches contain positions 25-48 on stations 3 and 4.
- Choose several teams' printed schedules and confirm one visit to each of their four physical fields.
- Load match 1 in Announcer and confirm four teams appear. Check station displays 1 and 2 and their station-specific queues.
- Mark both teams at each station ready through the existing equipment-fit mission question. Confirm the head referee receives a readiness alert for each station.
- Choose **Complete match & load next** and confirm match 2 uses stations 3 and 4 with its four teams.
- Submit and approve sample scores from both station groups and confirm one combined ranking list.
- Print the blocked day, master, station, and sample team schedules. Check lunch, judging rooms, room capacity, travel time, and actual printer legibility.
- Export a backup, close through the app, reopen the rehearsal event, and verify schedules and assignments remain available.

Record any unexpected behavior and the affected match/team numbers before the next event. These venue and operator acceptance checks remain for the event team to complete.

## Move teams and swap judging appointments

On **Match schedule**, find **Move teams and swap appointments**. These controls are available after a schedule has been generated or imported.

1. Choose **Move a team into an empty field**, **Swap two robot team runs**, or **Swap two judging appointments**.
2. Select the first team and its specific run or judging appointment. The list shows team number, name, match, station/field or judging room, and time.
3. Select the empty destination field or the second team. Empty fields in existing matches are listed, including fields vacated by an earlier move. A fully emptied match remains available for a later move.
4. Check the team turnaround and judging travel buffers. These values validate this change. An optional reason is saved in the audit history.
5. Choose **Preview change** and review the before/after assignments for every affected team.
6. Choose **Apply change**. If another operator changes the schedule or a match starts before saving, preview again.
7. Reprint affected schedules, notify queuers and referees, and use **Export schedule** to download an updated CSV.

Robot moves and swaps preserve each team run ID, round, and practice/ranked type. Teams on different rounds can play together. A swap exchanges the two selected runs' times, stations, fields, and match numbers. The app resets readiness for both affected matches so referees can confirm the new pairings.

Robot matches with a submitted scoresheet, completed matches, and a started/running active match are protected. Other upcoming matches remain editable while the event is running. Reset the active clock before changing a loaded, unstarted pairing. Use **Scorekeeping > Edit** to correct an already-submitted sheet assigned to the wrong team.

Judging swaps exchange complete appointments, including room, start, end, and duration. The preview checks robot/judging overlaps, lunch, and the chosen travel and turnaround buffers. A timing conflict must be resolved before the change can be applied.

Changes are saved atomically and recorded in the event audit history. The live master workbook, team pages, queueing, announcer choices, and printable schedules use the updated assignments. Existing scores elsewhere in the event remain attached to their original run IDs.

## Color day schedule

After generating or importing a schedule, choose **Print color day schedule** on **Match schedule** or **Documents**. It is included in **Print all documents**. The landscape Letter grid groups eight teams at a time, repeats team numbers and names across two-hour pages, and uses vertical five-minute time headings with colored robot and judging blocks. Up to 24 teams fit in each roster set; 48 teams produce two sets. Pit/row numbers follow roster order. Robot bars start at the scheduled time and span 2:30. Judging bars use the scheduled room and duration. Lunch is pink.

Open **Additional day schedule activities** to add opening ceremonies, breaks, or awards with start and end boxes. Save print activities, review overlap warnings, and reopen the printable. These notes print for every team and do not change match or judging times. Printing fetches the latest saved schedule, including team moves and judging swaps. Print in color at 100% scale, Letter landscape, with browser headers and footers disabled; select Save as PDF for a shareable document.

## Print schedules and team barcode cards

Open **Documents** to print individual items or the complete packet.

**Print all documents** includes the following when applicable.

- One schedule per team, arranged two per Letter page with a dashed cut line.
- Three master match schedules.
- One schedule for each station.
- Two judging schedules when judging appointments exist.
- One complete color day schedule.
- One pit sign and one cafeteria sign per team.

An odd final team leaves a blank half-page. Master and station schedules put each paired match on one row with its time and both teams. Individual team and station printing is available.

Check print preview, select Letter paper, and disable browser headers and footers. Check cut lines and page breaks before printing the full set.

On **Teams** or **Documents**, choose **Print team barcode cards**. Cards use Code 128 and contain the actual team number, without an IP address. They keep working when the server address changes. Preserve the white margins beside the bars and test an actual printed card with the event scanner. Team pages show schedules and published scores. Anyone who can reach the host can look up a team's numbered page.

## Pit and cafeteria signs

Open **Documents > Pit and cafeteria signs**. Print the complete pit set, complete cafeteria set, or choose a team and print one sign. Each team receives a landscape Letter page with its actual team number and name. Signs use the supplied UNEARTHED template artwork and automatically select UNEARTHED or the official BIOGLOW logo from the event season, in the bottom-right corner.

Open **Sign location and school names** to enter an optional event location and school/organization for each team, then choose **Save sign details** before printing. The event name comes from Event settings. Blank optional details stay blank. Sign details are stored with that event and included in backups. They can be edited after scheduling without changing matches or scores.

**Print all documents** includes one pit and one cafeteria sign per team, in addition to the existing schedules. For 48 teams, signs add 96 pages to the complete packet. Print signs separately if you only need one set. Use landscape Letter paper, color, 100% scale, and disable browser headers/footers. Review the preview and check your printer margins. Logo artwork is bundled with the EXE and does not require internet access.

## Team kiosk and barcode scanner

1. Keep the event app running on the host laptop. Use a separate kiosk computer connected to that host by Ethernet or event Wi-Fi. Students do not need to join the event network.
2. Connect a scanner that supports **Code 128**, configured as a **USB HID keyboard** with an **Enter/Return suffix**. A scanner that only reads QR codes is not suitable unless it also supports linear barcodes.
3. On the kiosk, open `http://HOST-IPV4:3000/team-kiosk`, replacing HOST-IPV4 with the host address shown in **Connect devices & PINs**. Use the port shown by the app if it differs from 3000.
4. Scan a team card. The kiosk shows that team's schedule and approved scores. Select **View mission scores** beside a score to expand a read-only sheet of outcomes and mission points. GP ratings, referee notes, student initials and pending scores are excluded. Paper/manual totals without mission answers say that details were not recorded.
5. Choose **Done · Next team** when finished. After **30 seconds without interaction**, the page automatically returns to scanning. Reading without interacting counts as inactivity; tapping, scrolling or using the keyboard extends the time. Refreshing the kiosk also returns to scan.
6. Test an unknown number, two different cards, mission expansion, Done, and the full 30-second timeout using the actual kiosk and printed cards before the event.

Scanning looks up team information; it does not mark a team present or change match readiness. Only the kiosk needs a connection to the host. No team PIN is required, and the kiosk cannot edit scores.

### Lock the Windows kiosk

Use a dedicated Windows kiosk account on a separate computer, rather than a browser session already signed in as event administrator. In Windows **Settings > Accounts > Other users > Set up a kiosk**, create a kiosk account and select **Microsoft Edge**. Choose **Digital/interactive signage** and set its URL to the team-kiosk address above. Start/sign in to that account. The kiosk opens without an address bar.

Protect the staff Windows account with a password. To leave Assigned Access, use **Ctrl+Alt+Delete**, sign out of the kiosk, and sign in to the password-protected staff account. This Windows password is the administrator exit credential; there is no webpage PIN that can securely prevent operating-system shortcuts. Edge fullscreen by itself is not a complete device lock. Assigned Access availability depends on the Windows edition and organizational policy; ask IT if Set up a kiosk is unavailable.

Microsoft setup reference: https://learn.microsoft.com/en-us/windows/configuration/assigned-access/quickstart-kiosk?tabs=settings

If the host address changes, update the kiosk's configured URL. Existing barcode cards still work.

## Referee form navigation

Received scores is collapsed by default. Select its heading to expand or collapse it. Advancing through student sign-off, the referee page, and final submission returns the page to the top.

## Match operation

### Queueing and readiness

Queuers select their station and view upcoming paired matches and the displayed team/readiness information.

On **Scoring**, referees select the correct team run. Choices include projected times and exclude runs with any submitted scoresheet. Choices refresh after schedule changes and reconnection while retaining an in-progress form.

The existing mission check **Equipment fits the permitted launch-area and height limits** determines readiness. Selecting **Yes** marks that team and field ready. When both scheduled teams of the same paired match are ready, the head referee receives an alert and the station queue advances to the next teams. Single-team matches cannot produce a two-team-ready alert.

The head referee reviews and acknowledges readiness alerts on **Head referee**. Optional locked-phone notifications are configured separately below.

### Announcer and clock

1. Select the scheduled match on **Announcer** and choose **Load match**.
2. Verify station, teams, and A/B fields.
3. Start when the responsible official authorizes the run.
4. **Pause** stops the clock silently. Start resumes remaining time.
5. **Abort match** produces the horn and records an abort reason.
6. **Reset** silently returns the robot clock to 2:30.
7. Choose **Complete match & load next** when ready to advance.

Pause before changing matches. Loading a robot match resets its clock. Queue advancement controls which teams should come forward. The announcer selects the match being timed.

### Referee submission

1. Select the team/run and enter the referee name.
2. Answer all required mission questions.
3. Review outcomes with the student and collect initials and confirmation.
4. Choose **Submit student sign-off**.
5. After the thank-you screen, choose **Next: referee only**.
6. Enter GP, private notes, and any flag, then choose **Final submit**.
7. Check the tablet outbox for confirmation of server receipt.

Student sign-off saves the draft locally. Final submit sends the completed sheet or queues it for retry. Required unanswered sections are highlighted. Changing signed mission outcomes requires fresh student sign-off.

If disconnected, preserve the tablet's browser session and storage. Reconnect and choose **Retry uploads** if needed. **Export tablet backup** preserves queued submissions for troubleshooting. Confirm server receipt before shutdown, event switching, or clearing browser data. Offline reopening after browser closure depends on HTTPS, caching, and the actual device.

### Scorekeeper review

On **Scorekeeping**, select the submission, review outcomes, enter the reviewer name, and approve publication. The left column lists Pending Submissions, followed by Approved Submissions. Select either a pending or approved entry and choose Edit to change mission answers, GP, or notes. Use Team / scheduled match to reassign a sheet entered under the wrong team. Enter your name and reason, save the changes, then approve the pending revision. A destination run with a current submission is protected. The original run reopens for scoring when its sheet moves. Edited mission answers are recalculated automatically and the original submission remains in revision history. Corrections and manual totals require their paper-verification explanation.

Rankings use approved, unflagged, current ranked submissions. Practice runs are excluded. Teams without published scores appear below teams with published scores, including a published zero.

## Judges workbook handoff

For BIOGLOW, use **Judges export · BIOGLOW** on **Documents**.

1. Agree on a single working workbook with the Judge Advisor.
2. Choose **Initialize empty official template** for the first handoff. Leave the file empty to use the bundled template.
3. Set teams advancing, prepared-by name, and initialization metadata.
4. Choose **Draft** while inputs are incomplete, or **Final** after required scores and GP are approved.
5. Select **Preview workbook**, review changes and blockers, then download the workbook and audit report.
6. For later updates, choose **Update latest judges workbook** and upload the judges' latest saved working file.
7. Open the result in Microsoft Excel, recalculate, save, close, and reopen. Have the Judge Advisor verify it before awards.

The integration supports up to 200 teams and five official rounds. Preview reports roster, workbook, capacity, and missing-input problems. Scheduled judging rooms and workbook pods are separate settings. Rubrics and award deliberation are maintained in Excel.

Use the documented GP-zero no-show export exception only with the head referee or Judge Advisor's agreement through its explicit control. Rehearse native Excel recalculation and the actual awards workflow.

### Game-specific overlay appearance

Overlay styling follows the event's selected season automatically. BIOGLOW uses luminous green accents, a dark aquatic palette, and rounded award graphics. UNEARTHED uses earth tones, surveying lines, and angular award graphics. Match, awards, rankings, lunch, and station displays use the selected game's visual treatment. Station and field colors continue to identify playing locations.

Four-team match overlays give team names a wider area beside the team number, larger text, and line wrapping. Keep the OBS Browser Source at **1920 x 1080** and use **Fit to Screen**. After updating the EXE, refresh existing OBS Browser Sources to load the current styles. Rehearse with the longest team names on the actual program output.

## Awards presentation

Open **Awards** using the administrator or announcer role. Judges choose the recipients, and the coordinator enters the award name, place or recognition, team number, and team name.

1. Enter the award name and optional place, such as **Champion's Award** and **1st Place**. Suggestions are available, and custom wording is supported.
2. Enter the actual team number. A matching roster entry fills the team name. Review the name and edit it if needed. Teams outside the event roster can be entered manually.
3. Use **Add another team** for a shared award graphic, with up to four teams. Review the graphic in **Preview**.
4. Choose **Save award** to add it to the announcement list. Awards stay with the selected event and are included in event backups.
5. When the team is announced, choose **Show** beside that award. The separate awards overlay displays the award, place, team number, and team name over the camera video.
6. Choose **Clear graphic** when the presentation is finished, or choose **Show** on the next award to replace it. **Show again** replays the entrance animation.

The **On air** panel identifies the currently displayed award. Saved entries are available to administrators and announcers. Display and other volunteer roles receive the selected live graphic. A graphic stays on screen until it is cleared or replaced. Save edits, then press **Show** when ready to update the graphic. Deleting the award currently on air also clears it.

Multiple coordinator sessions check for changes before saving. If another session changes the announcement list, the editor asks you to cancel editing and reopen the saved award. Review that entry before making further changes.

Use the **OBS awards Browser Source** URL shown on Awards, ending in `/displays/awards`. The AV guide below explains the 1920 x 1080 Browser Source and display-PIN sign-in. For an AV computer on the network, use the event host's LAN address from **Connect devices & PINs**.

Before the ceremony, rehearse saving two awards, showing the first, showing the second, replaying a graphic, and clearing it. Check team names, places, video placement, and readability on the actual stream output.

## OBS scene switching

In Event settings, use OBS automatic camera switching to connect to OBS and assign a scene to each station. Loading a match, including Complete match & load next, selects that station's scene. Follow the complete setup and rehearsal steps in [AV-SETUP.md](AV-SETUP.md).

## Head-referee phone alerts

1. In the desktop toolbar, choose **Phone alerts** and **Enable phone alerts**.
2. Wait for the secure forwarding link to connect.
3. Scan the QR code and sign in on the phone with the referee PIN.
4. On iPhone, add the HTTPS page to the Home Screen and reopen that icon.
5. Choose **Enable lock-screen alerts on this phone** and allow notifications.
6. Choose **Send test alert**, lock the phone, and verify delivery.

The forwarding helper is bundled. The host and phone require internet for push delivery. Restarting forwarding changes its temporary address. Switching events and importing an event require enrolling the phone with the current event and link.

Share the secure link with staff. It forwards access to the server, with role-PIN authentication on volunteer pages. Check notification permission, Focus / Do Not Disturb, internet, and battery restrictions if the test fails. Use the connected Head referee page for local on-screen monitoring. Test the actual locked phone before event day.

## Where your event is saved

Open this location in File Explorer's address bar.

```text
%APPDATA%\FLL Event Control V2
```

The Windows user profile stores the event library separately from the EXE. The root contains `events.json`, desktop settings, and `desktop.log`. Each event has its own folder, PIN file, and `event-data` directory containing SQLite, audit records, Excel records, uploaded images, and backups.

The desktop **Event data** and **Backups** buttons open the active event's folders.

Moving the EXE to another ordinary folder under the same Windows account preserves access to that account's library. On another computer or Windows account, import an exported event backup. The EXE internally extracts its runtime to a temporary folder when launched.

## Backups, importing, and closing

### Save during the event

On **Event health**, choose **Download portable backup ZIP** and copy it to another drive or computer. It includes a restore snapshot, audit records, workbook, and supported local assets.

The host also maintains `master-scoring.xlsx`, original submissions in `submitted-scoresheets`, rotating JSON snapshots, and shutdown ZIP backups. Keep the live master workbook closed in Excel so it can be replaced. Download a copy to inspect. Check **Event settings** for automatic master Excel save status.

Backups include submissions the server has received. Check every tablet for pending uploads before the final backup. An external copy protects against host or disk failure.

### Import a backup

1. On **Select Event**, choose **Import Event**.
2. Select an exported JSON or ZIP backup.
3. Review event name, date, team count, runs, scores, and audit count.
4. Choose **Import & open**.
5. Verify roster, schedules, scores, active match, and clock.
6. Distribute the imported event's new PINs and enroll phone alerts again.

Each import creates a separate library event. ZIP imports preserve archived scoresheets and uploaded sponsor assets. JSON restores event state and audit history, and supported Excel records are regenerated. Use the portable ZIP when moving a complete event with uploaded images.

The imported robot clock is stopped at 2:30. The snapshot limit is 4.5 MB and archive limit is 128 MB. Retain the original backup if import fails and read the error. An interrupted import may offer **Resume import**, or ask you to choose the original backup again.

### Close cleanly

1. Finish runs and confirm all tablet uploads.
2. Review outstanding scores and save an external backup.
3. Pause the clock.
4. Choose **Close app** and confirm saving and closing.
5. Wait for the app window to close before shutting down Windows.

Resolve backup-save errors and retry. After an unexpected shutdown, reopen the EXE, select the same event, check recent submissions and review status, reconnect tablets, and verify the active match and clock before continuing.

### Update the app

Finish uploads, export a backup, and close the running app. Replace the EXE with a newer trusted release and open it under the same Windows account. Select the event and verify devices, roster, schedules, scores, OBS login, and audio.

## Troubleshooting

| Symptom                        | Checks and recovery                                                                                                             |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| Windows blocks the EXE         | Verify the release source, review SmartScreen, and involve school IT if device policy blocks it.                                |
| Event missing from the library | Check the Windows account. Import a backup from the other computer or account.                                                  |
| Device cannot connect          | Use the displayed host LAN address and port. Check host power, network adapters, private firewall access, and Wi-Fi isolation.  |
| Port already occupied          | Close an older server instance you recognize and retry. Coordinate with IT if another application owns the port.                |
| Referee choices empty          | Verify the selected event has a schedule and remaining unsubmitted runs. Allow reconnection and background refresh to complete. |
| Schedule controls locked       | A sheet has been submitted. Create another event for fresh generator testing.                                                   |
| Tablet upload pending          | Preserve browser data, reconnect to the correct event, inspect the outbox error, retry, and export the tablet backup if needed. |
| Score missing in rankings      | Check approval, flags, practice status, and pending correction revisions.                                                       |
| Master Excel save failure      | Close the live workbook, retry the current-master download, and check disk space and folder access.                             |
| Event switch blocked           | Pause the timer and finish reported uploads. Inspect offline tablets directly.                                                  |
| Phone alert missing            | Verify current HTTPS link, enrollment, permissions, internet, Focus settings, and paired-team readiness.                        |
| OBS login screen or no sounds  | Follow AV-SETUP.md for Interact, display PIN, audio enablement, and routing.                                                    |

For support, record release version, event name, page, exact error, and last action. `desktop.log` helps diagnose startup. Share backups and screenshots through an appropriate private channel because they can contain team data, initials, private notes, and credentials.

## Event-day checklist

### Before opening

- [ ] Host power, sleep settings, clock, time zone, and network checked.
- [ ] Correct event, season, roster, station labels, and schedules verified.
- [ ] Printed packet and sample team barcode card checked.
- [ ] Volunteer PINs distributed and real devices connected.
- [ ] Scoring, GP, student sign-off, approval, and rankings rehearsed in a rehearsal event.
- [ ] AV checklist in AV-SETUP.md completed.
- [ ] Actual locked-phone alert tested if used.
- [ ] Backup copied to another device.

### Before leaving

- [ ] All tablet outboxes clear and received scores accounted for.
- [ ] Reviews and corrections complete.
- [ ] Judges handoff checked in Excel.
- [ ] Portable backup and required reports copied off the host.
- [ ] App closed through its backup-and-close workflow.

## Release verification

Version 2.9.1 passed 103 automated tests, including sign season selection, team identity, saved location and school fields, administrator permissions, and complete-packet coverage. The desktop test saves sign details and exports both seasons. Other checks cover including barcode rendering, mission-only disclosure, inactivity reset, and public kiosk routes. The real desktop tests also exercise kiosk form lookup, mission expansion, Done, automatic reset, and printable barcode cards. The schedule and awards tools are covered by service, HTTP, and real desktop form tests. Awards checks cover private preparation, roster lookup, preview, live presentation, editing, replay, clear, transparent output, and restart persistence. The desktop browser checks cover scorekeeper mission editing and reapproval, original scoresheet preservation, collapsed received scores, page scrolling, and station switching through a simulated OBS protocol server. Version 2.1.2 previously passed seven complete event simulations with 1,514 checks.

The simulations used browser clients and controlled network conditions. Rehearse the actual tablets, venue network, printer, Excel workbook, speakers, and phone notifications before tournament operation.
