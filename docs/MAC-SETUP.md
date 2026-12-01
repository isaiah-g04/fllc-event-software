# Mac preview

Native macOS previews are available for both Apple Silicon (M-series) and Intel Macs. Both require macOS 13 or later. [Download the preview](https://github.com/isaiah-g04/fllc-event-software/releases/tag/v2.10.0-beta.1). A Windows EXE cannot be opened directly in macOS. Until the Mac preview is published, a Mac can view event webpages served by a Windows host on the same reachable network.

## Install the preview

1. In **Apple menu > About This Mac**, look for **Chip** (Apple Silicon) or **Processor** (Intel).
2. Download the matching Mac DMG from the release marked Preview.
3. Open the DMG and drag **FLL Event Control V2** into Applications. Eject the DMG and open the installed app.
4. Select or create a separate rehearsal event first. No Node installation or terminal is required.
5. Allow local-network access when macOS asks so volunteer devices can reach the host. Use **Connect devices & PINs** for the actual address and port.
6. Rehearse team import, schedule generation, scoring and approval, PDF printing, OBS, backup/import, and any phone alerts before event use.

Initial previews are not notarized by Apple and may be blocked by Gatekeeper. Do not disable macOS security protections. If macOS blocks the preview, use Apple's documented per-app approval process for a copy whose source you trust, or wait for a signed and notarized release. School-managed devices may require IT approval.

## Event storage

Mac event data is stored separately from the application under:

`~/Library/Application Support/FLL Event Control V2`

Use the app's **Event data** and **Backups** buttons to open the correct event folders. Replacing the app does not replace this library. Windows and Mac libraries are independent; transfer events using portable backup/import.

## Preview acceptance

A release build must pass automated server tests and its packaged-app desktop checks on the matching Mac architecture. This does not replace a rehearsal on the JA's actual Mac, network, printer, Excel version, and OBS equipment. The official workbook's calculation and final results still need checking in the JA's Excel environment.

Apple guidance: https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac
