# ZoomStat

ZoomStat shows Zoom meeting statistics in the macOS menu bar. Check the video resolution and audio quality you send to other participants.

## Quick start

Use macOS 14 or later and Zoom Workplace for Mac with English labels. Install Xcode or Swift 5.9 or later.

If you have a local build in Applications, back it up before you copy the app.

```zsh
git clone https://github.com/chicksonspeed/ZoomStat.git
cd ZoomStat
./scripts/build-app.sh
cp -R build/ZoomStat.app /Applications/
open /Applications/ZoomStat.app
```

1. Allow **ZoomStat** in **System Settings → Privacy & Security → Accessibility**.
2. Join a Zoom meeting.
3. From the ZoomStat menu, select **Open Zoom Statistics**.

Check the menu bar for connection values. Keep the Statistics panel open. You can minimize it.

## Features

- **Profiles.** Save different sets of menu bar values.
- **Alerts.** Set thresholds for latency and packet loss.
- **Logs.** Save meeting statistics as CSV and JSON Lines.

![ZoomStat showing send and receive rates for a meeting](docs/popover.png)

## Read the menu bar

For example, `V↑720p 29fps` means you send 720p video at 29 frames per second. Select **Receiving** to check incoming data.

## Permissions and logging

ZoomStat uses macOS Accessibility to read the Statistics panel and switch tabs. If you enable logging, check `~/Library/Application Support/ZoomStat/Logs` for files.

Without a signing certificate the app is ad-hoc signed, and macOS treats every rebuild as a new app. Remove ZoomStat from the Accessibility list and add it again after each rebuild, or set `ZOOMSTAT_SIGN_IDENTITY` to a code-signing identity so the permission sticks.

If the menu bar item is hidden behind the notch or a full-screen meeting, open ZoomStat again from Spotlight or Finder to get the same view in a regular window.

## Command-line tool

```zsh
swift build --product zoomstat-cli
.build/debug/zoomstat-cli              # prints statistics every second
.build/debug/zoomstat-cli --once       # one complete sample
.build/debug/zoomstat-cli --json --log # JSON output + CSV/JSON logs
swift test
```

## Project layout

```
Sources/ZoomStatCore/        Model, provider, parser, health, alerts, logging
  Zoom/ZoomUILabels.swift    Every Zoom version/language-dependent string
  Zoom/…                     Accessibility access to Zoom's Statistics panel
  System/SystemMetrics.swift Native CPU, memory, network and proxy readings
Sources/ZoomStat/            SwiftUI menu bar app
Sources/zoomstat-cli/        Command-line proof of concept
research/                    Accessibility probes and captured panel fixtures
```

If a Zoom update changes the Statistics panel, dump its structure with `research/axdump Settings 14` and update `ZoomUILabels.swift`.

See [RESEARCH.md](RESEARCH.md) for the investigation.

## Limitations

- Zoom's Settings window must stay open on the Statistics page (minimized is fine).
- Labels are matched in English; other Zoom languages need their strings added to `ZoomUILabels.swift`.
- Video bitrate isn't shown by Zoom 6.5, so ZoomStat doesn't show it either.
- Audio send values are only reported while your microphone (or shared computer sound) is live.

ZoomStat is an independent project and is not affiliated with or endorsed by Zoom Video Communications.
