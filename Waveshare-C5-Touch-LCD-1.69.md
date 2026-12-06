**Firmware 1.21.0 — stable personal-build baseline (user-reported).** SignalScout runs directly on the **Waveshare ESP32-C5-Touch-LCD-1.69**. It uses one ESP32-C5 for the UI and both RF bands. [Compare C5 variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants).

## Hardware

| Part | Detail |
| --- | --- |
| Chip | ESP32-C5HR8; 2.4 and 5.8 GHz reception |
| Memory | 16 MB flash, 8 MB PSRAM |
| Display | 1.69" 240 × 280 ST7789V2 IPS |
| Touch | CST816S capacitive touch |
| Audio | ES8311 codec and speaker; voice, tones and Geiger sound packs |
| Battery | 3.7 V LiPo through the MX1.25 socket; BQ27220 fuel gauge |
| Keys | BOOT and PWR |
| RGB LED / microSD | Neither is present on this board |

## Controls and alerts

- Tap a result to open its scanner. Swipe left to go back; drag to scroll lists. Double-tap a plot for its full-screen view and tap the video for fullscreen video.
- **BOOT:** one press mutes or unmutes, two presses dismiss or reacknowledge, and a hold ignores the current alert.
- **PWR:** press to blank the screen; hold for 3 seconds to power off. Alerts still sound with the screen blank.
- Open **Alerts** or **Settings → Alerts & Sound** for voice, repeat timing, sound packs, screen flash, sensitivity and volume. Use **Test alerts** to preview the choices.
- The menu shows the LiPo percentage when a battery is present. Low-battery warnings start at 15%, critical at 5%, unless charging.

## Build and install

Open the [online installer](https://vale-solutions.github.io/SignalScout/) or [download the offline installer](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Flasher.html), then choose **Waveshare ESP32-C5-Touch-LCD-1.69** in **Board model**. Its matching 1.21.0 firmware is included, without embedded custom wallpaper. Both flashers verify the 16 MB flash size; choosing the exact board is still necessary because the NM-CYD-C5 uses different display hardware.

To compile your own firmware:

Current `main` keeps editable source in `firmware-src/`; v1.21.0 and earlier tags retain `espsoup/`. Use the build guide from the checkout you are building.


Use the toolchain in [Build from Source](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Build-from-Source), then run from the repository root:

```powershell
$defaults = 'sdkconfig.defaults;sdkconfig.defaults.esp32c5;sdkconfig.defaults.cyd-c5;sdkconfig.defaults.waveshare-c5-touch169'
idf.py -C firmware-src -B build-ws169 -DIDF_TARGET=esp32c5 "-DSDKCONFIG=build-ws169/sdkconfig" "-DSDKCONFIG_DEFAULTS=$defaults" -DSCOUT_VIDEO_PROBE=OFF build
```

Flash the images using the offsets in that build's `flash_args`; use the board-specific build, not a different board's prebuilt image. [Build instructions](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/build.md#waveshare-esp32-c5-touch-lcd-169-stable-personal-build-baseline).

## Limits

- The missing microSD slot means no SD wallpapers or CSV export.
- There is no onboard RGB LED; use the screen flash and speaker for alerts.
- The screenshots below use this board's own 240 × 280 layout and published configuration; the RF readings are demo fixtures.
- These notes describe the current source. They do not establish RF accuracy or battery-gauge accuracy on a particular board.

## 1.21 screenshots

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement. These use this board's own display dimensions.

![Main Menu](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/waveshare-c5-touch169/scout-menu.png)

![Settings hub](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/waveshare-c5-touch169/scout-settings.png)

![Alerts](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/waveshare-c5-touch169/scout-alerts.png)

[Full 1.21 gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery).
