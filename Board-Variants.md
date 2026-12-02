FPV Scout now builds for three hardware setups. The **RockBase NM-CYD-C5** is the released board covered by the rest of this wiki (1.19.0). The other two are **experimental** and live on the `main` branch only; there is no release or offline installer for them yet.

| Variant | Hardware | Screen and input | Status |
| --- | --- | --- | --- |
| [RockBase NM-CYD-C5](#rockbase-nm-cyd-c5) | ESP32-C5, 16 MB flash, 8 MB PSRAM | 240 × 320 resistive touch | Released (1.19.0) |
| [Waveshare ESP32-C5-LCD-1.47](#waveshare-esp32-c5-lcd-147) | ESP32-C5HF4, 4 MB flash, no PSRAM | 172 × 320, no touch, BOOT button + optional rotary encoder | Experimental, `main` |
| [S3-C5 dual board](#s3-c5-dual-board) | Waveshare ESP32-S3-Touch-LCD-1.69 + C5 Mini (ESP32-C5HF4) | 240 × 280 capacitive touch on the S3 | Experimental, `main` |

Features added on `main` since 1.19.0 that apply to every board are listed under [New on main for all boards](#new-on-main-for-all-boards).

## RockBase NM-CYD-C5

The reference board. Install it with the offline HTML installer: [Installation and Recovery](https://github.com/VALE-SOLUTIONS/FPV-Scout/wiki/Installation-and-Recovery). Builds from `main` add the colour LED, sound and flip options below. Build it with `firmware/sdkconfig.scout` as described in [Build from Source](https://github.com/VALE-SOLUTIONS/FPV-Scout/wiki/Build-from-Source).

## Waveshare ESP32-C5-LCD-1.47

A small C5 board with a 1.47" 172 × 320 ST7789 display, a WS2812 colour LED and a TF slot. The same Scout firmware runs on it with a narrow layout: menu results split over two lines, Remote ID and control cards stack, and button labels are shortened.

### Controls

There is no touch screen, so the **BOOT** button drives everything (RESET is the chip reset):

| Press | Action |
| --- | --- |
| Short press | Next page: Menu → Video Scan → Control → Remote ID → Spectrum → Signal Log |
| Hold about 1 s and release | The page's left button (Menu: open the analog result; Scan: rescan; Spectrum: change band) |
| Hold 2 s | The page's right button. On the Menu it rotates the screen: portrait → landscape → portrait 180° → landscape 180° |

Optional rotary encoder: **A = IO15**, **B = IO27**, push switch = **TX (GPIO11)**, common to GND. Turning changes page (and scrolls entries in Signal Log), pushing does the page action. The BOOT button keeps working with or without the encoder.

### Limits

- No PSRAM, so there is no scan-page waterfall and fullscreen video shows no picture. The video preview is drawn at 4:3.
- Settings, Signal Calibration and the Composite Bench are not reachable without touch.
- Wi-Fi SoftAP is disabled to fit in internal RAM; Bluetooth Remote ID still runs.
- Two of the capture pins (IO2, IO12) were never loopback-measured, so analog video detection may be weaker than on the RockBase.

### Build and flash

```powershell
$defaults = 'sdkconfig.defaults;sdkconfig.defaults.esp32c5;sdkconfig.defaults.cyd-c5;sdkconfig.defaults.waveshare-c5-lcd147'
idf.py -C espsoup -B build-waveshare -DIDF_TARGET=esp32c5 "-DSDKCONFIG=build-waveshare/sdkconfig" "-DSDKCONFIG_DEFAULTS=$defaults" -DSCOUT_VIDEO_PROBE=OFF build
```

While Scout runs, this board's USB port stops accepting writes. Before flashing, hold **BOOT**, tap **RESET**, release **BOOT**, then flash from the build folder with `esptool --before no-reset --after watchdog-reset write-flash @flash_args`. [Build guide](https://github.com/VALE-SOLUTIONS/FPV-Scout/blob/main/docs/build.md)

## S3-C5 dual board

Two boards working together: a **Waveshare ESP32-S3-Touch-LCD-1.69** runs the Scout UI, 2.4 GHz scanning, Control Links and Wi-Fi/Bluetooth Remote ID, while a **C5 Mini** sweeps 5362–5945 MHz and sends sweep reports and IQ snapshots to the S3 for the analog and digital classifiers.

- **Pairing:** Settings → **C5 connection**. *Auto pair* accepts a nearby unpaired C5 powered within three seconds of the S3; *Confirm once* shows the C5's MAC for you to confirm. Saved pairs reconnect on later starts. **Forget paired C5** clears it.
- **Link:** encrypted ESP-NOW by default. An optional one-way UART (C5 GPIO11 TX → S3 GPIO44 RX, plus GND, 460800 baud) carries sweep reports only. Never wire the C5 TX to S3 GPIO11, which is touch SDA.
- **Status strip:** every page shows the measured S3 battery voltage (top right) and **C5 connected / paused / waiting**.
- **Touch gestures:** swipe right = Back, swipe left on Spectrum = change band, swipe up/down in Signal Log = page.
- **Sound packs:** Settings → **Geiger sound** (or Home → **Sound**) picks Classic, Cricket, Scritch, Warble or Ticking. Lower pitch means 2.4 GHz, higher pitch means 5.8 GHz.
- **Not available:** SD wallpapers and export, wired composite output, 180° flip and the colour LED (the board has none of that hardware).

Video over the wireless link is a progressively rebuilt grayscale snapshot, not continuous video. Ready-built images are in [`firmware/s3-c5`](https://github.com/VALE-SOLUTIONS/FPV-Scout/tree/main/firmware/s3-c5). Full guide, build commands and USB diagnostics: [S3-C5 guide](https://github.com/VALE-SOLUTIONS/FPV-Scout/blob/main/docs/s3-c5.md) · [Validation notes](https://github.com/VALE-SOLUTIONS/FPV-Scout/blob/main/docs/s3-c5-validation.md)

## New on main for all boards

### Colour signal LED

When the LED is on and Scout has a signal, the RGB LED shows what it is:

| Colour | Signal |
| --- | --- |
| Yellow | Analog video |
| Orange | Digital video |
| Green | Control link (ExpressLRS or DJI-like) |
| Blue | Remote ID |

The LED flashes at random intervals like a Geiger counter: around 1 flash per second for a weak signal, up to about 30 for a strong one. On a scanner page it shows that page's signal type; elsewhere it shows the strongest threat in the order analog, digital, control, Remote ID. Strength is relative spectral contrast, not calibrated dBm.

### Sound, LED and screen settings

- **LED On / Off** and **Sound On / Off** in Settings are saved across restarts. Sound adds a click to each LED flash (the RockBase speaker). Boards without a buzzer show **No sound**.
- **Portrait / Landscape** and a separate **Flip** button rotate the screen in 90° and 180° steps. Touch follows the flip.

### Faster analog waterfall

The scan-page waterfall now adds a row about once a second while an analog channel is held (boards with PSRAM).
