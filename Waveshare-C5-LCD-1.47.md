**Firmware 1.21.0 — stable personal-build baseline (user-reported).** SignalScout runs on the Waveshare ESP32-C5-LCD-1.47 from the `main` branch. Its matching 1.21.0 package without embedded custom wallpaper is included in the [online installer](https://vale-solutions.github.io/SignalScout/) and [offline download](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Flasher.html); choose **Waveshare ESP32-C5-LCD-1.47** before connecting. Other boards: [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants).

## Hardware

| Part | Detail |
| --- | --- |
| Chip | ESP32-C5HF4, dual-band 2.4 / 5 GHz radio |
| Memory | 4 MB flash, **no PSRAM** |
| Display | 1.47" 172 × 320 ST7789 SPI LCD |
| Touch | None |
| LED | WS2812 RGB on GPIO8 |
| Sound | No buzzer; sound controls are omitted |
| Storage | TF (microSD) slot |
| Buttons | **BOOT** (GPIO28) and **RESET** |

### Pins used by Scout

| Function | GPIO |
| --- | --- |
| LCD SCK / MOSI | 7 / 6 |
| LCD CS / DC / RST | 23 / 24 / 26 |
| Backlight | 10 |
| TF CS / MISO | 4 / 5 |
| RGB LED | 8 |
| BOOT | 28 |
| Optional encoder A / B / push | 15 / 27 / 11 (TX) |

## Layout

The 172-pixel-wide screen uses a narrow layout: each Main Menu result takes two lines, Remote ID and Control Link cards stack, Signal Log values sit under their labels, and buttons use short labels (Auto, Save, 5.8 GHz). Landscape uses a short layout with one-line menu cards and a larger video preview. The video preview is drawn at 4:3.

## Controls

There is no touch screen, so **BOOT** drives everything. **RESET** restarts the chip.

| Press | Action |
| --- | --- |
| Short press | Next page: Menu → Video Scan → Control → Remote ID → Spectrum → Signal Log |
| Hold about 1 s, then release | The page's left button. Menu: open the analog result. Video Scan: rescan. Spectrum: change band. |
| Hold 2 s | The page's right button. On the Menu this rotates the screen: portrait → landscape → portrait 180° → landscape 180°. The choice is saved. |

### Optional rotary encoder

Wire a standard quadrature encoder with a push switch: **A → IO15**, **B → IO27**, **push → TX (GPIO11)**, common → **GND**. No resistors are needed. Turning changes page, or scrolls entries in the Signal Log. Pushing does the page action, or goes back from a Signal Log entry. BOOT keeps working whether or not the encoder is connected.

## Colour LED

The onboard RGB LED shows the signal type: yellow analog, orange digital, green control link, blue Remote ID. It flashes faster for stronger signals, Geiger-counter style. See [Board Variants → Colour signal LED](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants#colour-signal-led).

## Limits

- Without PSRAM there is no scan-page waterfall, and fullscreen video shows no picture.
- Settings, Signal Calibration and the Composite Bench need touch, so they are not reachable. The LED and sound use their defaults.
- Wi-Fi SoftAP is disabled to fit internal RAM. Remote ID listening is still built in, but its RAM headroom has not been verified on this board.
- Two video-capture pins (IO2, IO12) were never loopback-measured, so analog video detection may be weaker than on the NM-CYD-C5.

## Build and flash

Current `main` keeps editable source in `firmware-src/`; v1.21.0 and earlier tags retain `espsoup/`. Use the build guide from the checkout you are building.

From the repository root, with ESP-IDF 6.0.2 and Rust 1.100.0:

```powershell
$defaults = 'sdkconfig.defaults;sdkconfig.defaults.esp32c5;sdkconfig.defaults.cyd-c5;sdkconfig.defaults.waveshare-c5-lcd147'
idf.py -C firmware-src -B build-waveshare -DIDF_TARGET=esp32c5 "-DSDKCONFIG=build-waveshare/sdkconfig" "-DSDKCONFIG_DEFAULTS=$defaults" -DSCOUT_VIDEO_PROBE=OFF build
```

While Scout runs, this board's USB port stops accepting writes. To flash:

1. Hold **BOOT**, tap **RESET**, release **BOOT**. The screen goes blank in download mode.
2. From `firmware-src/build-waveshare`, run `python -m esptool --chip esp32c5 -p <port> --before no-reset --after watchdog-reset write-flash @flash_args`.

[Build guide](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/build.md#waveshare-esp32-c5-lcd-147-stable-personal-build-baseline)

## 1.21 screenshots

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement. These use this board's own display dimensions.

![Narrow Main Menu](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/waveshare-c5-lcd147/scout-menu.png)

![Video scanner](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/waveshare-c5-lcd147/scout-video-found.png)

![Signal Log](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/waveshare-c5-lcd147/scout-signal-log.png)

[Full 1.21 gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery).
