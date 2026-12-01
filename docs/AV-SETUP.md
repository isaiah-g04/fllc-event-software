# AV setup · FLL Event Control Launchpad

## For the announcer and production crew

This guide covers the bundled version 2.9.1 application. Complete the event and network setup in [Operator guide](USER-GUIDE.md) first.

The host laptop owns the event schedule, team selection, shared clock, readiness, scoring, and rankings. The AV computer runs OBS, camera switching, speaker routing, recording, streaming, and the finished audience video. The app supplies browser graphics and recorded match cues.

## 1. Choose the equipment layout

### One computer

Run the EXE and OBS on the same Windows laptop. Use the local loopback address for the OBS source, with the port shown by the app. Volunteer devices still connect through the laptop's LAN address.

### Separate event and AV computers

Run the EXE on the event host and OBS on the production computer. Connect both to the same reachable event network. Use the event host's LAN address in OBS. Prefer stable wired connections when available and arrange power for both computers.

### Dedicated screens

Pit rankings and station timers can run in fullscreen browsers on additional devices. A projector showing the finished camera-and-graphics program receives output from OBS through your venue's video equipment.

| Equipment          | Connection or source                                              |
| ------------------ | ----------------------------------------------------------------- |
| OBS computer       | Host LAN address and display PIN                                  |
| Pit screen         | Host `/displays/pit` page and display PIN                         |
| Station 1 screen   | Host `/displays/table/1` page and display PIN                     |
| Station 2 screen   | Host `/displays/table/2` page and display PIN                     |
| Audience projector | Finished OBS program through HDMI or venue distribution           |
| Venue speakers     | Chosen OBS monitoring device through the audio interface or mixer |
| Internet audience  | OBS streaming output and your streaming service                   |

Local overlay graphics and match audio travel over the event network. Internet is needed for a livestream and optional phone push notifications.

## 2. Start the correct event

1. Open **FLL Event Control V2.exe** on the host.
2. Select the intended tournament and verify its name in the event banner.
3. Open **Connect devices & PINs**.
4. Record the host's event-network address and the **Read-only display** PIN for the AV operator.
5. Confirm OBS can reach the host before configuring the overlay.

Use the exact port shown by the app. Example URLs in this guide use port 3000.

A separate AV computer might use `http://192.168.1.50:3000`. OBS on the host itself can use `http://127.0.0.1:3000`. Replace the example address with the host's actual address. Check Wi-Fi isolation and the host's private-network firewall access if another computer cannot connect.

## 3. Add the OBS Browser Source

1. In your program scene, add a **Browser Source** named **Match overlay**.
2. Enter the overlay URL for your equipment layout.

Separate AV computer example

```text
http://192.168.1.50:3000/displays/overlay?audio=1
```

OBS running on the event host

```text
http://127.0.0.1:3000/displays/overlay?audio=1
```

3. Set source width to **1920** and height to **1080**.
4. Enable **Control audio via OBS**.
5. Leave **Shutdown source when not visible** unchecked.
6. Leave **Refresh browser when scene becomes active** unchecked.
7. Place the source above camera sources and use **Transform > Fit to Screen**. Remove unintended cropping.
8. Right-click the source and choose **Interact**.
9. Sign in as **Read-only display** using the selected event's display PIN.
10. If **Enable match audio** appears, click it through Interact.

OBS uses its own browser session. Signing into a normal browser on the same computer does not sign in the OBS source. After a host restart or event switch, use Interact to sign in again if prompted.

### Canvas and graphic placement

Use a 1920 × 1080 program canvas for the direct layout described here. During robot matches, the overlay occupies the bottom **270 pixels**. The upper **810 pixels** are transparent for cameras. Between-match rankings use the lower strip. Lunch uses the full source canvas.

Keep the source at its full dimensions so lunch content remains visible. Check the whole scene at the actual output resolution. Camera framing should leave the lower strip clear of important action.

### Reuse the same source

When adding the overlay to another scene, choose the existing **Match overlay** source. Maintain one audio-enabled source instance in the production setup.

For a separate silent browser overlay, omit the query string.

```text
http://192.168.1.50:3000/displays/overlay
```

## 4. Route sounds to the room and stream

### Basic venue arrangement

1. Connect the production computer's intended output or audio interface to the venue mixer or speakers.
2. In OBS audio settings, select that output as the **Monitoring Device**.
3. In **Advanced Audio Properties**, set **Match overlay** to **Monitor and Output**.
4. Include the source in the audio track used by your stream and recording.
5. Confirm its mixer channel is unmuted and set an appropriate level.
6. Test at a low speaker level, then set the working venue level with the audio operator.

Monitoring sends the source to the chosen physical output. Output sends it to the enabled recording or stream tracks. Check both paths independently.

Choose the monitoring device explicitly. A newly connected HDMI display or headset can change the Windows default output.

### Prevent duplicate sound paths

Check the OBS mixer and signal path for duplicate capture of the same cue. If the monitoring output is also captured by **Desktop Audio**, it can feed a second copy into the recording or stream. Route the overlay directly to the intended tracks and configure desktop capture accordingly.

On the venue mixer, check that the computer feed is present once. If the mixer also returns audio to OBS, check that its return avoids feeding the same match cues back into the production mix. Coordinate the final routing with the venue audio operator.

Keep microphones, commentator audio, and match cues on clearly identified channels. Adjust cue levels in relation to speech and check for clipping in OBS and the physical mixer.

## 5. Understand the recorded cues

| Timer action               | Recording     |
| -------------------------- | ------------- |
| Start a new robot run      | CHARGE.wav    |
| Reach 20 seconds remaining | TimeToRun.wav |
| Robot clock expires        | BUZZER.wav    |
| Explicit Abort match       | FOGHORN.wav   |
| Pause, resume, or reset    | Silent        |
| Lunch countdown            | Silent        |

The spoken **TheGameBeginsIn321** recording is bundled for future synchronized pre-start support. The current app leaves that recording inactive.

The audio follows server timer events. Starting after a pause resumes remaining time without repeating the start cue. An abort requires the corresponding reset or advancement workflow. Ordinary volunteer pages use the shared clock while the audio-enabled overlay produces the match sounds.

The overlay loads the required recordings before arming audio. If loading fails, its audio control offers a retry. Recover the connection and use Interact to retry. Initial loads and lengthy disconnections skip old cues. Refreshing the source will therefore skip an earlier start sound.

## 6. Match, between-match, and lunch graphics

### Robot matches

The announcer chooses a scheduled match and selects **Load match**. Confirm station, team numbers, and A/B colors on the overlay before starting. The overlay follows this selected match.

The station colors come from **Event settings**. The queue's next-team selection can advance when both referees are ready. The announcer's loaded match determines the shared running clock.

### Between matches

After natural timer expiration, the timer and teams remain for ten seconds. The lower strip then changes to a horizontal crawl of published rankings. Loading the next robot match restores timer and team graphics. Reset also returns to the match view. A paused clock stays in its match view.

Only approved, unflagged, current ranked scores appear in published rankings. Pending submissions can account for a delay between a team finishing and its result appearing.

### Lunch

Reserve lunch through **Include lunch break** when generating the schedule. When ready, the announcer chooses **Lunch break** and **Load match**. Completing the final pre-lunch match can also load the scheduled lunch entry when it is next in the running order.

Lunch starts a countdown using its scheduled duration, or one hour when lunch is unscheduled. The overlay fills the frame with scrolling rankings and rotating sponsors. Pause, resume, and reset operate on lunch silently. At zero, lunch graphics remain until the announcer advances or loads a robot match.

Use **End lunch & load next** to continue. Loading a robot match restores a stopped 2:30 robot clock. Loading lunch is an operator action. A wall-clock lunch time does not interrupt a running match automatically.

## 7. Add lunch sponsors

Administrators configure **Event settings > Lunch sponsors**.

1. Prepare or paste a CSV with `company,logo` columns.
2. Select the matching local logo files.
3. Set the rotation interval and save sponsors.
4. Load lunch in a rehearsal event and inspect the full-screen composition.

```csv
company,logo
Example Company,example.png
Community Partner,partner.jpg
Our Volunteers,
```

Match logo filenames exactly. Local PNG, JPEG, and WebP files are supported, each under 3 MB. The list supports up to 100 sponsors and rotation intervals from 5 to 120 seconds. Quote company names containing commas. A blank logo displays the company name.

URL-based logos must be reachable from the AV computer. Uploaded local files are available over the local event network. Check sponsor image contrast, aspect ratio, and name legibility on the venue screen.

Importing a new sponsor list replaces the prior list. The portable backup ZIP includes uploaded sponsor assets for event transfer. JSON stores their references.

## 8. Configure pit and station screens

1. Connect the screen's computer or browser device to the event network.
2. Open the host's address and sign in as **Read-only display**.
3. Open **Displays** and choose the intended view.
4. Use browser fullscreen and check power-saving settings.

Pit rankings

```text
http://192.168.1.50:3000/displays/pit
```

Station 1 timer

```text
http://192.168.1.50:3000/displays/table/1
```

Change the final number for another configured station. Verify the label and field orientation against the physical station. Inactive stations show standby. Check the screen from the team's actual viewing position.

Finished audience video comes from your production system. Connect the projector through the venue's chosen HDMI, extender, distribution, or streaming arrangement. Test that path alongside the browser displays.

## 9. Rehearse the complete signal chain

Use a separate rehearsal event so sample scores stay in that event.

1. Load a scheduled robot match and verify both team numbers and station colors.
2. Start it and hear the start cue in the room.
3. Pause and confirm silence. Resume and confirm the start cue stays silent.
4. Let the run reach 20 seconds and zero. Verify both recordings and the ten-second transition to rankings.
5. Load another run and test explicit abort, then reset.
6. Load lunch and inspect full-screen rankings, sponsors, pause, reset, and advancement.
7. Make a short local OBS recording and listen to the saved file.
8. Verify voice microphones and cues are audible at suitable levels in both the venue and recording.
9. Test a host restart and sign-in recovery in the rehearsal event.
10. Select the real event, reconnect OBS using its display PIN, and verify its initial match and audio state.

A local recording can verify the stream-style output mix before a livestream account is connected. Walk the room and check projector visibility, lip synchronization, cue level, and text legibility. Verify the actual livestream separately if one is planned.

## 10. Recovery during the event

| Symptom                                  | Recovery steps                                                                                 |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------- |
| OBS displays a login page                | Open Interact and sign in with the active event's display PIN.                                 |
| Overlay cannot reach the host            | Confirm the host is running and its event, address, port, firewall, and network connection.    |
| No overlay audio channel                 | Verify Control audio via OBS, the audio-enabled URL, and audio enablement through Interact.    |
| Mixer moves but venue is silent          | Check monitoring mode, selected device, physical cable, mixer input, mute, and output routing. |
| Venue hears cues but recording is silent | Check output tracks, source track selection, and recording/stream audio configuration.         |
| Recording contains doubled cues          | Check duplicated sources, Desktop Audio capture of monitoring output, and mixer return paths.  |
| Audio retry button appears               | Restore network access and retry through Interact. Verify audio arming before the next match.  |
| Start cue absent after reconnect         | Old cues are skipped. Verify the current clock and rehearse a fresh start when authorized.     |
| Graphic strip positioned incorrectly     | Check 1920 × 1080 source size, source transforms, scene canvas, and unintended cropping.       |
| Lunch graphics cut off                   | Restore the full-size source and check full-screen scene composition.                          |
| Wrong teams or station displayed         | Confirm the selected event and the match loaded by the announcer.                              |
| Sponsor image missing                    | Check uploaded filename or remote image reachability, then inspect a local upload.             |
| Rankings lack a finished team's score    | Ask scorekeeping to check receipt, approval, flags, practice status, or a pending correction.  |

Coordinate recovery with the announcer and head referee. If timing or audio fails during a run, follow the event officials' match procedure. Verify clock state and the selected match before restarting production sources.

After an event switch, host restart, or host address change, revisit all OBS and dedicated-screen URLs and sessions. A new phone-alert forwarding link is separate from these LAN connections.

## AV opening checklist

- [ ] Correct tournament, station layout, and initial match selected.
- [ ] Host and production computer powered and sleep disabled for operation.
- [ ] Host LAN address and port recorded.
- [ ] OBS source signed in with the display PIN.
- [ ] Source set to 1920 × 1080 and positioned above cameras.
- [ ] One audio-enabled source reused across scenes.
- [ ] Source stays loaded across scene changes.
- [ ] All four active cues tested.
- [ ] Pause, resume, reset, and lunch verified silent.
- [ ] Venue and recording/stream routes checked independently.
- [ ] Duplicate audio paths and clipping checked.
- [ ] Pit and station screens show their correct views.
- [ ] Sponsors and lunch layout checked at output resolution.
- [ ] Local recording watched and listened to.
- [ ] Announcer, head referee, and AV crew agree on start and recovery cues.

## AV closing checklist

- [ ] Recording and livestream ended intentionally.
- [ ] Recordings saved to the intended drive and checked.
- [ ] Event operator confirms final submissions and backups.
- [ ] OBS and dedicated screens closed after event operations end.
- [ ] Event app closed through its backup-and-close workflow.

## Automatic station camera switching

Version 2.9.1 can switch the live OBS program scene whenever the announcer loads a match. This includes **Complete match & load next**. Assign a scene to each station so its camera is selected for the newly loaded match.

### Configure OBS

1. Create the scenes you want to use, such as **Yellow Station** and **Green Station**, and add the corresponding camera and overlay sources.
2. In OBS, open **Tools > WebSocket Server Settings**. Enable the WebSocket server, keep authentication enabled, and note its password and port. The default port is **4455**.
3. Leave OBS running. If OBS uses a separate computer, note that computer's LAN IPv4 address and allow its WebSocket connection through the private event-network firewall.

OBS Studio 28 and newer include the WebSocket server. The integration uses protocol 5 and changes the live program scene, including when OBS Studio Mode is enabled. Official guidance is available at https://obsproject.com/kb/remote-control-guide and https://github.com/obsproject/obs-websocket.

### Configure Event Control

1. In the event app, open **Event settings > OBS automatic camera switching**.
2. Enter the OBS computer address. Use **127.0.0.1** when OBS and Event Control run on the same laptop. For separate computers, enter the OBS computer's LAN address.
3. Enter the WebSocket port and password.
4. Choose **Connect & get scenes**. This saves the connection settings and loads scene names from OBS.
5. Assign **Station 1 scene** to **Yellow Station** and **Station 2 scene** to **Green Station**, or choose the names that match your actual setup.
6. Optionally assign a lunch scene. A blank assignment keeps the current output for that activity.
7. Enable **Enable automatic switching**, then choose **Save connection and scene assignments**.
8. Use the station test buttons to verify each mapping. These buttons change the live OBS program.
9. In a rehearsal event, load a station-1 match and confirm the Yellow scene. Complete it and load the next station-2 match, then confirm the Green scene.

Scene names must match OBS exactly. The scene controls offer the names received from OBS. Reuse the existing audio-enabled overlay source in both camera scenes to keep one match-audio path.

The announcer page shows OBS connection status and the last scene selected by Event Control. Automatic reconnection runs after a connection loss. A failed scene switch appears in the status message. Once reconnected, load the intended match again to issue a fresh switch. Reconnection leaves manual scene choices in effect until a fresh load or test command.

To take manual control, turn off **Enable automatic switching** and save. OBS scene buttons remain available at all times. The next match load can select its assigned scene again while automatic switching is enabled.

OBS credentials and scene assignments are saved locally with the selected event, outside its exported event state. After importing the event onto another laptop, configure that laptop's OBS connection. The password field stays blank when reopened so a saved password can be retained without displaying it.

## Four-team simultaneous matches

When two stations share a match number, the OBS overlay displays all four teams with the shared clock. Each station timer shows its own A/B teams. Completing the match advances the entire four-team match together.

For automatic OBS scene switching, assign the same combined scene to both stations in a simultaneous pair. For example, assign a scene covering stations 1 and 2 to both station mappings, then a scene covering stations 3 and 4 to both of those mappings. The scene for the loaded run's station is used. Rehearse odd-to-even and even-to-odd advancement with the actual camera views.

## Awards overlay for the ceremony

The coordinator controls award graphics from **Awards** on the event laptop, using the administrator or announcer role. Prepare the award names, places, team numbers, and team names, then choose **Save award**. **Show** presents a saved graphic, **Show again** replays it, and **Clear graphic** clears the overlay. Each graphic can include one to four teams.

### Configure OBS

1. Create or open the OBS scene that will show the awards camera.
2. Add a **Browser Source** called **Awards overlay** above the camera source in the Sources list.
3. Copy the **OBS awards Browser Source** URL from the app's Awards page. Its path is `/displays/awards`. On a separate AV computer, use the event host's LAN address and actual port. On the host laptop itself, the loopback address is supported.
4. Set the source width to **1920** and height to **1080**. Use **Transform > Fit to Screen**.
5. Leave **Shutdown source when not visible** and **Refresh browser when scene becomes active** unchecked so the source stays connected to the coordinator.
6. Right-click the source, choose **Interact**, and sign in as **Read-only display** using the selected event's display PIN. After switching events or restarting the event server, use Interact to sign in again if prompted.
7. On the event laptop, save a rehearsal award and choose **Show**. Confirm the award name, place, team number, and team name appear over the camera. The graphic enters along the lower part of the screen and the rest of the source is transparent.
8. Choose **Clear graphic** and confirm the camera remains visible. Rehearse **Show** on a second award and **Show again** on an existing award.

A typical separate-computer source URL is `http://192.168.1.50:3000/displays/awards`. Replace the example host and port with the values shown by the event app.

The awards graphic is silent and remains displayed until the coordinator clears it or shows another award. Save corrections and press **Show** to put the corrected graphic on air. Keep the Browser Source at its full canvas size, position it above the ceremony camera, and review the final program output before announcements.

Use **On air** on the coordinator page to confirm what is selected. Award entries and the selected live graphic are saved with the event, so check that panel when resuming a ceremony. For a shared award, review all recipient names in the preview before choosing **Show**.

### Game-specific overlay appearance

Overlay styling follows the event's selected season automatically. BIOGLOW uses luminous green accents, a dark aquatic palette, and rounded award graphics. UNEARTHED uses earth tones, surveying lines, and angular award graphics. Match, awards, rankings, lunch, and station displays use the selected game's visual treatment. Station and field colors continue to identify playing locations.

Four-team match overlays give team names a wider area beside the team number, larger text, and line wrapping. Keep the OBS Browser Source at **1920 x 1080** and use **Fit to Screen**. After updating the EXE, refresh existing OBS Browser Sources to load the current styles. Rehearse with the longest team names on the actual program output.

