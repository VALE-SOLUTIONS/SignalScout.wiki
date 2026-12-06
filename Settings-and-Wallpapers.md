## Settings hub

Open **Settings** from the main menu. Firmware **1.21.0** groups controls into **Analog**, **Digital**, **Control**, **Remote ID**, **Display**, **Calibration**, and **Alerts & Sound**.

![1.21 Settings hub on NM-CYD-C5](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-settings.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement. The [gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery) also shows the Waveshare layouts.

## Display, orientation and touch

Open **Settings → Display** for **Orientation**, **Flip 180**, **Wallpaper**, **Next wallpaper image**, **Button opacity**, **Start page**, and **Calibrate touch** where supported. Choices save across restarts. The capacitive 1.69 panel does not need resistive-touch calibration.

![1.21 Display settings on NM-CYD-C5](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-display.png)

![1.21 Display settings in landscape](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-display-landscape.png)

Briefly hold the center of each calibration cross, then release. The CYD stores calibration for each orientation. Hold **BOOT** while powering on normally to request calibration; BOOT with RESET enters download mode instead. [Installation and Recovery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery).

**Start page** cycles through the available screens and saves the visible selection. **Main Menu** opens the scanning menu; **Video Scan** opens the video scanner. [Walkthrough](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page#4-choose-the-startup-page).

## Scanner behavior and alerts

**Settings → Analog → Auto rescan** controls automatic sweeps after sync loss and channel reconsideration. It is enabled by default and saved across restarts.

![1.21 Analog settings with Auto rescan and calibration](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-analog-settings.png)

Open **Alerts** on the main menu or **Settings → Alerts & Sound** for supported sound, LED, vibration, screen-flash and sensitivity controls. Voice-capable boards also offer repeat timing and callout style. Use **More** for another page of rows when present. **Test alerts** previews the choices.

![1.21 CYD alerts including clicks, LED and vibration](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-alerts.png)

Rows depend on the board: the 1.69 has voice and speaker controls, while the CYD package has speaker clicks and the optional GPIO4 vibration output. [Board comparison](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants).

## Signal Calibration

Choose **Settings → Calibration** for the four tools, or open a signal-type tile and its **Calibrate** row. [Step-by-step guide](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Calibration).

## Load your own wallpaper

On boards with a supported microSD slot:

1. Use a **FAT32** or **exFAT** microSD card. Save any existing files before formatting.
2. Create `wallpapers` at the card root. Add PNG images or GIFs up to **2 MiB** and **640 × 640** pixels each.
3. Insert the card and open **Settings → Display → Next wallpaper image** to cycle in alphabetical order.
4. Choose **Main**, **All**, or **Off** in **Wallpaper**. The mode and file choice are saved.

The root files `wallpaper.png` and `wallpaper.gif` are fallback choices when the folder has no eligible images; PNG takes priority. Images use a centered crop and GIFs loop. Use 240 × 320 artwork for CYD portrait or 320 × 240 for landscape.

The 1.21.0 packages contain no embedded personal wallpaper. The USB command `WALLPAPER OFF` disables SD wallpapers and saves the choice. `WALLPAPER?` reports the filename, load result and mode; `WALLPAPER RELOAD` retries loading. The 1.69 has no microSD slot. The LCD 1.47 has no touch access to these Settings pages.

[Troubleshooting](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Troubleshooting)
