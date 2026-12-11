# Command Central

A do-everything command center for macOS: a tabbed dashboard, a menu-bar icon, and a global **⌥ Space** command palette, all in one native app.

It's built with SwiftUI + AppKit and compiled with plain Swift Package Manager, with no Xcode project. I use it every day as my study tracker, launcher, snipping tool and dashboard.

![Home](docs/home.jpg)

## Features

**⌥ Space palette.** Summon it from anywhere. You can:
- launch apps and open sites;
- add a task (`task buy notebook`) or save a note (`note remember this`);
- start a study stopwatch (`track maths`) or a focus timer (`focus 45`);
- set an alarm (`alarm 7:30 wake up`);
- search Google, YouTube or Wikipedia (`g`, `yt`, `wiki`);
- do inline maths (`12*45+8`, where ⏎ copies the result);
- open Chrome or Brave, incognito too;
- post to Discord (`discord hello team`);
- run Claude Code in the built-in terminal (`claude explain closures`);
- toggle dark mode or Wi-Fi, lock the screen, empty the trash, and more.

You can add your own commands (URL, shell, app or folder) in the Commands tab.

![Commands](docs/commands.jpg)

**16 tabs.** You can reorder them, hide the ones you don't use, and jump between them with ⌘1–⌘0.

| Tab | What it does |
|---|---|
| **Home** | A customizable widget grid: clock, study hours, streak, tasks, focus timer, now playing, weather, sun, world clock, sleep. |
| **Tracker** | Study hours per subject or per task, with a stopwatch, focus-timer auto-logging, idle auto-stop, a daily goal, current and best streaks, a 14-day chart, and week/month/all-time breakdowns. |
| **Tasks & Notes** | Quick capture from the palette. Tasks are tagged by subject, and ▶ starts tracking that task. |
| **Snips** | A remake of the Windows 11 Snipping Tool, opened with ⇧⌘S. It freezes the screen, then offers rectangle, freeform lasso, window or full-screen capture. Quick Markup lets you draw on the selection, and there's also text extraction (OCR to the clipboard), a colour picker with a pixel loupe, and a delayed capture. Every snip goes to a day-by-day gallery and a full editor (pen, highlighter, arrows, shapes, text, crop, undo/redo, Copy Text). |
| **Weather & Map** | Current conditions, a 12-hour rain outlook, sunrise and sunset, severe-weather alerts, and nearby earthquakes from USGS on a MapKit map. It uses Open-Meteo, so no API keys are needed. |
| **Clocks** | World clocks, alarms with sound and banners, and sleep estimated from your Mac's sleep and wake events. |
| **Terminal** | A real zsh in a tab (SwiftTerm), with a one-click Claude Code launcher. |
| **System / Windows / Clipboard / Media / Calendar** | Live CPU, memory and disk stats with a process list and kill; windows across Spaces; clipboard history; media controls; upcoming calendar events. |
| **Settings** | Accent colours and background themes, hotkey presets, launch at login, default tab, tab labels, idle limit, clipboard size, subjects and quick links. |

![Tracker](docs/tracker.jpg)

![Clocks and System](docs/time.jpg)

## Performance

Version 0.9 was a performance overhaul:
- Each monitor only runs while its tab or widget is on screen.
- AppleScript media polling runs off the main thread.
- System stats come from Mach host statistics instead of spawning `top`.
- Palette results are cached per keystroke.

The app idles at about 0.3% CPU.

![System](docs/system.jpg)

## Build & run

Requirements: macOS 15 or later, and a Swift toolchain (Xcode Command Line Tools are enough: `xcode-select --install`).

```sh
git clone https://github.com/Harshal-Mishra/CommandCentral.git
cd CommandCentral
./build.sh
open dist/CommandCentral.app
```

`build.sh` compiles a release binary and assembles `dist/CommandCentral.app`. If there's no local signing certificate, it falls back to an ad-hoc signature.

## Notes

- All data stays local, as JSON in `~/Library/Application Support/CommandCentral/`. Nothing is sent anywhere, except the weather and earthquake lookups and any Discord message you choose to send.
- Window titles and snips need Screen Recording permission; calendar events need Calendar access. Both are optional.

## How it was built

I built this with **Claude Code**: I steered feature by feature, tested each version on my own Mac, and pushed back when something felt slow or looked wrong. That feedback is what drove the 0.9 performance pass and the third rewrite of the snipping tool.
