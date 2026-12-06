# SignalScout Wiki

SignalScout is a receive-only scanner for **ESP32-C5 boards**. Both browser installers let you select any of the four C5 variants and load its matching firmware. The CYD and both Waveshare display builds use firmware **1.21.0** from the stable personal-build baseline (user-reported). Headless is **1.21.0-headless** and remains experimental, with hardware testing on standby. The scanning main menu checks analog video, digital video, control links and Remote ID. Tap a result to open its dedicated scanner, or choose a shortcut for settings and bench tools.



[Online installer](https://vale-solutions.github.io/SignalScout/) 

[Download the offline installer](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Flasher.html) 

[See all features](https://github.com/VALE-SOLUTIONS/SignalScout#features)

![Portrait main menu](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-menu.png)

The universal **firmware and installer release is v1.21.0**. All four packages were rebuilt from the latest personal-build feature code without embedded custom wallpaper. The screenshots show the actual 1.21.0 C firmware UI with demo signals. See the [1.21 Screenshot Gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery) for each display board, Settings, Display and Alerts. [Installer release notes and checksums](https://github.com/VALE-SOLUTIONS/SignalScout/releases/tag/v1.21.0) · [Historical firmware release](https://github.com/VALE-SOLUTIONS/SignalScout/releases/tag/v1.19.0)

## Set up your board

- [1.21 Screenshot Gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery)
- [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants) compares the four C5 setups: [NM-CYD-C5](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/NM-CYD-C5), [Waveshare C5 Touch LCD 1.69](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-Touch-LCD-1.69), [Waveshare C5 LCD 1.47](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-LCD-1.47) and [Headless C5 Mini](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Headless-C5-Mini).
- [Getting Started](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Getting-Started) covers the supported board, first boot and touch controls.
- [Online and Offline Simulator](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Offline-Simulator) lets you try the demo in your browser or download the same self-contained HTML for offline use.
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
- [Roadmap](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Roadmap) tracks remaining C5 power, display and hardware-validation work.
- [Credits and License](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Credits-and-License) covers the upstream projects and distribution terms.
- [Install SignalScout](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery) 

SignalScout is the current project name. Versioned screenshots, tagged source and unchanged release firmware can retain the former branding. Current source builds use `signal_scout.bin`; historical tags retain their original filenames. [Branding and compatibility](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/branding.md).
