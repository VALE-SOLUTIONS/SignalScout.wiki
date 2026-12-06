## What you need

- A **RockBase NM-CYD-C5** with an ESP32-C5, **16 MB flash** and **8 MB PSRAM**. Match the model printed on the board before flashing. The installer checks the chip and flash size over USB. Builds and testing status for other C5 boards are on [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants).
- A data-capable USB-C cable connected to the **native ESP32 USB-C port**.
- Desktop Chrome or Edge for the offline browser installer.
- An optional FAT32 or exFAT microSD card for wallpapers and Signal Log exports.
- An optional powered analog FPV source on a known channel for checking reception on the bench.

Get the latest offline HTML, open it from disk, select **RockBase NM-CYD-C5** for this walkthrough, and choose **Connect board**. The other board selections load their own packages; follow their board guides. Save the verified backup if you may want to restore the factory image. [Installation and Recovery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery)

![Offline installer ready to connect, showing the NM-CYD-C5 target and the board selector](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/offline-installer.png)

Screenshot of the actual offline installer before a board is connected.

## First boot

1. After the installer verifies the write, press **RESET** with **BOOT** released.
2. If you see calibration crosses, tap and briefly hold the center of each one. Release before the next target.
3. The board opens the scanning **Main Menu** by default and cycles through video, control links and Remote ID.
4. Tap **Analog Video** to open Video Link Scanner, or tap **Settings → Display** to select a startup page, orientation or wallpaper. [Screenshot walkthrough](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page)

![Released NM-CYD-C5 main menu with scanner and settings shortcuts](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-menu.png)

Firmware-rendered 1.19.0 screen with simulated signals; this is a UI example, not a live RF measurement.

| Screen | What it does |
| --- | --- |
| Video Link Scanner | Sweeps analog presets, opens an analog picture on confirmed sync, and reports likely digital RF activity. |
| Control Link Scanner | Shows a 2.4 GHz waterfall and experimental control link alerts. |
| Spectrum | Shows spectrum traces and waterfalls for 2.4 and 5.8 GHz. |
| RemoteID Check | Lists recent broadcasts heard over Wi-Fi or Bluetooth LE. |
| Signal Log | Shows saved detections and exports them to microSD. |
| Composite Bench | Previews grayscale patterns and provides an optional wired composite test signal. |
| Settings | Controls startup page, orientation, touch calibration, wallpaper, the LED test and auto rescan. It also opens [Signal Calibration](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Calibration). |

For a first analog check, tap **Analog Video**, select **Manual**, open **Channel**, and tune to the preset or frequency of your own test source. Give the preview time to fill after sync is confirmed. [Video Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Video-Link-Scanner)
