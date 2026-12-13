<p align="center"><img src="assets/logo.png" width="128" alt="Bixat Studio logo"></p>

# Bixat Studio — Releases

A lightweight screen recorder for macOS that makes recordings look polished with no editing: it zooms in automatically where you click, draws a smooth cursor, frames the video on a background, and exports a crisp MP4 fast.

This repository hosts the downloads only, not the source code.

## Download

Get the latest version from **[Releases](https://github.com/bixat/bixat_studio_releases/releases/latest)**.

| Platform | File |
|---|---|
| macOS 12.3+ (Apple Silicon) | `BixatStudio-<version>-macos-arm64.dmg` (or `.zip`) |
| Windows 10/11 | coming soon |
| Linux | coming soon |

## Features

- **Auto-zoom on clicks:** zooms follow your clicks and pan between them; adjust, add or delete them on the timeline.
- **Smooth cursor:** the cursor is recorded separately, smoothed and redrawn, with an optional click ripple.
- **Beautiful framing:** gradient, colour or image backgrounds, padding, rounded corners, shadow and aspect ratios (16:9, 9:16, 1:1, 4:3…).
- **Trim and export:** trim the recording and export H.264 MP4 at 720p, 1080p or 4K using the hardware encoder.
- **System audio and microphone.**
- **Crash recovery:** an interrupted recording is offered for recovery at the next launch.
- **Stays out of the shot:** the countdown and stop control are never recorded. Stop with the floating control, the menu bar or ⌘⇧2.

## Installing on macOS

1. Open the `.dmg` and drag **Bixat Studio** into **Applications**.
2. This build is not notarized yet, so the first time macOS blocks it: open **System Settings › Privacy & Security** and click **Open Anyway** next to Bixat Studio (or right-click the app › **Open**).
3. When asked, allow **Screen Recording** (and **Microphone** if you record your voice), then choose **Quit & Reopen**.

## Feedback

Questions or bugs: open an [issue](https://github.com/bixat/bixat_studio_releases/issues).

Built by [Bixat](https://bixat.dev) with Flutter and the open-source [bixat_screen_recorder](https://pub.dev/packages/bixat_screen_recorder) package.
