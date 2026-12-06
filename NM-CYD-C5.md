The **RockBase NM-CYD-C5** is the reference board for SignalScout and now runs firmware **1.21.0** from the latest personal-build baseline, without embedded custom wallpaper. Both universal browser installers now offer all four C5 board selections; all display builds are Stable (user-reported), while headless remains experimental. The rest of this wiki describes it unless a page says otherwise. Other boards: [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants).

## Hardware

| Part | Detail |
| --- | --- |
| Module | ESP32-C5-WROOM-1-N16R8, dual-band 2.4 / 5 GHz radio |
| Memory | 16 MB flash, 8 MB PSRAM |
| Display | 2.8" 240 × 320 ST7789 IPS SPI LCD, portrait or landscape |
| Touch | XPT2046 resistive, calibrated per orientation |
| LED | WS2812 RGB on GPIO27 |
| Sound | Speaker on GPIO26 |
| Storage | microSD slot (FAT32 / exFAT) |
| Buttons | **BOOT** (GPIO28) and **RESET** |
| Extras | P5 connector for the wired composite (PAL/NTSC) bench output |

### Pins used by Scout

| Function | GPIO |
| --- | --- |
| LCD SCK / MOSI / MISO | 6 / 7 / 2 |
| LCD CS / DC | 23 / 24 (reset is tied to EN) |
| Backlight | 25 |
| Touch CS / IRQ | 1 / 3 |
| SD CS | 10 |
| RGB LED | 27 |
| Speaker | 26 |
| BOOT | 28 |

## Features

Everything in this wiki works on this board: the scanning [Main Menu](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page), [Video Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Video-Link-Scanner) with fullscreen video, the [Spectrum and Waterfall](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Spectrum-and-Waterfall) pages, [Control Links](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Control-Link-Scanner), [Remote ID](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/RemoteID-Check), the [Signal Log](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Log-and-CSV) with microSD export, [wallpapers](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Settings-and-Wallpapers), [Signal Calibration](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Calibration) and the [Composite Bench](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Composite-Bench).

Version 1.21.0 includes:

- The **colour signal LED**: yellow analog, orange digital, green control link, blue Remote ID, flashing faster for stronger signals.
- **Settings → Alerts & Sound** for Geiger clicks, sound packs, LED, screen flash, sensitivity and optional vibration.
- **Settings → Display** for orientation, **Flip 180**, wallpaper, opacity and startup page.
- A faster analog waterfall on the scan page.

Details: [Board Variants → Current firmware features](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants#current-c5-firmware-features).

## Install and build

- Release: use the offline HTML installer. [Installation and Recovery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery)
- From source: `firmware/sdkconfig.scout` with ESP-IDF 6.0.2. [Build from Source](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Build-from-Source)
- The board's native USB keeps working while Scout runs, so app-only updates flash without pressing any buttons. Use BOOT + RESET download mode only for recovery.

## 1.21 screenshots

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement. These use this board's own display dimensions.

![Main Menu](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-menu.png)

![Settings hub](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-settings.png)

![Alerts](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-alerts.png)

[Full 1.21 gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery).
