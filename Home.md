# SignalScout Wiki

SignalScout is a standalone receiver for the **RockBase NM-CYD-C5**. The scanning main menu checks analog video, digital video, control links and Remote ID. Tap a result to open its dedicated scanner, or choose a shortcut for settings and bench tools.

[Install SignalScout](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery) · [Online installer](https://vale-solutions.github.io/SignalScout/) · [Download the offline installer](https://github.com/VALE-SOLUTIONS/SignalScout/releases/latest/download/SignalScout-Offline-Flasher.html) · [See all features](https://github.com/VALE-SOLUTIONS/SignalScout#features)

![Portrait main menu](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-menu.png)

This wiki covers **SignalScout 1.19.0**. The firmware-rendered screenshots use simulated signals. [Release notes](https://github.com/VALE-SOLUTIONS/SignalScout/releases/tag/v1.19.0)

![SignalScout board lineup: released NM-CYD-C5 and four experimental setups](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/guides/board-lineup.svg)

Hardware overview; the board pages below describe the controls and limits of each setup.

## Set up your board

- [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants) compares every supported board, with pages for the [NM-CYD-C5](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/NM-CYD-C5), the [Waveshare C5 LCD 1.47](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-LCD-1.47) the [Waveshare S3 AMOLED 2.06 watch](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-S3-AMOLED-2.06) and the screenless [Headless C5 Mini](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Headless-C5-Mini). It also covers the S3-C5 dual board and the colour LED, sound and flip options added on `main` since 1.19.0.
- [Getting Started](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Getting-Started) covers the supported board, first boot and touch controls.
- [Offline Simulator](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Offline-Simulator) lets you try the controls with demo signals in a standalone HTML file.
- [Installation and Recovery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery) covers both installers, backup, manual download mode, flashing and restoring.

## Use the scanners

- [Scan All and Start Page](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page) shows how to use the scanning main menu, follow a result and choose a startup screen, with step-by-step screenshots.
- [Video Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Video-Link-Scanner) covers Auto, signal lock, fullscreen video and digital alerts.
- [Channels and Manual Tuning](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Channels-and-Manual-Tuning) has the 48 preset frequencies and direct tuning instructions.
- [Spectrum and Waterfall](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Spectrum-and-Waterfall) explains both graphs and their scales.
- [Control Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Control-Link-Scanner) describes 2.4 GHz ExpressLRS and DJI-like measurements.
- [RemoteID Check](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/RemoteID-Check) covers Wi-Fi and Bluetooth listening.
- [Signal Log and CSV](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Log-and-CSV) explains stored entries, timestamps and export.

## Customize, test and build

- [Signal Calibration](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Calibration) walks through capturing and saving a separate bench reference for video, control links and Remote ID.
- [Settings and Wallpapers](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Settings-and-Wallpapers) covers orientation, calibration, the LED and microSD images.
- [Composite Bench](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Composite-Bench) covers the on-screen preview and wired PAL/NTSC patterns.
- [Troubleshooting](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Troubleshooting) lists fixes for USB, video, touch and SD issues.
- [Build from Source](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Build-from-Source) covers the release configuration, host tests and browser installer builds.
- [Validation and Limitations](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Validation-and-Limitations) explains what the bench and host tests established.
- [Roadmap](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Roadmap) lists planned work: sleep mode, brightness and volume controls, C5 wiring diagrams for the 2.06 watch and a full model comparison.
- [Credits and License](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Credits-and-License) covers the upstream projects and distribution terms.

SignalScout is the current project name. Versioned screenshots, tagged source and unchanged release firmware can retain the former branding. Current source builds use `signal_scout.bin`; historical tags retain their original filenames. [Branding and compatibility](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/branding.md).
