## Orientation and touch

- **Orientation** switches between portrait (240 × 320) and landscape (320 × 240). The selection persists across restarts.
- **Calibrate touch** recalibrates the current orientation. Scout stores a separate calibration for each one.
- When prompted, briefly hold the center of each calibration cross, then release. Hold **BOOT** while powering on normally to request calibration. The manual download-mode sequence uses **BOOT** with **RESET**. [Installation and Recovery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery)

![Settings screen](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-settings.png)

![Released Settings screen in landscape orientation](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-settings-landscape.png)

The same 1.19.0 firmware Settings page in landscape. Current source builds have reorganized settings.

## Scanner behavior and LED

- **Auto rescan** is on by default and saved across restarts. A fresh sweep starts after five seconds without qualifying video sync on a held analog channel. Turn it off to hold the frequency while a source recovers.
- The red LED pulses from 1 to 30 Hz during an analog hold with recent sync. The rate follows relative spectral strength. **Test LED** plays 1, 5 and 30 Hz for one second each.

The current release replaces **Test LED** with **LED On / Off** and **Sound On / Off**, colour the LED by signal type, and add a **Flip** button beside Portrait / Landscape. [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants#current-c5-firmware-features)

**Start page** cycles through the available screens and saves the visible selection for the next boot. **Main Menu** opens the scanning menu and **Video Scan** opens the dedicated video scanner. [Screenshot walkthrough](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page#4-choose-the-startup-page)

## Signal Calibration

Tap **Signal Calibration** to select and save a bench reference. Analog Video, Digital Video, Control Links and Remote ID have separate workflows. [Step-by-step guide](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Calibration)

## Load your own wallpaper

1. Format or use an existing **FAT32** or **exFAT** microSD card. Copy any files you want to keep before formatting.
2. Create a folder named `wallpapers` at the card root. Add PNG images or GIFs, each up to **2 MiB** and **640 × 640** pixels.
3. Insert the card and open Settings > Display. Tap **Next image** to cycle in alphabetical order. The chosen filename and load result appear in Settings.
4. Choose **Main** for the main menu, **All** for the supported wallpaper backgrounds, or **Off** to hide it. Scout saves the mode and file selection.

The root files `wallpaper.png` and `wallpaper.gif` are fallback choices when there are no eligible images in the folder. PNG takes priority there. The wallpaper uses a centered crop. Use 240 × 320 artwork for portrait or 320 × 240 for landscape to fit that orientation. Animated GIFs loop.

The 1.21.0 packages contain no embedded personal wallpaper. The USB console
command `WALLPAPER OFF` disables SD wallpapers and saves the choice. `WALLPAPER?`
reports the active mode.

For an SD mount error, reseat the card and check the filesystem. If the card mounts but an image fails, try a small PNG in `/wallpapers` and select it again. Over the USB console, `WALLPAPER?` reports status and `WALLPAPER RELOAD` retries loading from the main menu or Settings. [Troubleshooting](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Troubleshooting)
