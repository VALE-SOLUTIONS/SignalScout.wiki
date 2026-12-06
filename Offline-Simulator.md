# Offline Simulator

[Open the online simulator](https://vale-solutions.github.io/SignalScout/simulator/) in Chrome or Edge, or choose its **Download for offline use** button and open the saved HTML. You can also [download the offline simulator directly](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Simulator.html).

Both versions use the same interactive demo, with no board, installation or network connection needed after downloading. The simulator models the **1.19.0 interface**, while the current firmware is **1.21.0**; use the [1.21 gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery) for the current display layout.

![Actual online simulator with the offline-download option](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/online-simulator.png)

![Actual browser screenshot of the offline simulator with the CYD screen and bench-signal controls](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/offline-simulator.png)

Actual browser screenshot of the 1.19.0 simulator. All signals and measurements on this page are demo data.

## Try a video scan

1. On the simulated CYD, tap **Analog Video** and wait for R4 to lock. Tap the graph to switch between the sweep and waterfall. Tap the picture to enter and exit fullscreen.
2. In **Bench signals → Analog Video**, choose a different **Band** and **Channel** to move the demo source. With **Auto rescan** enabled, the scanner waits through the sync-loss timeout and reacquires the source on its new channel. Lower **Analog LQ** below 81% to see a recheck while the source stays on the same channel.
3. Tap **Manual**, then **Channel** to choose a preset or enter a frequency. Tap **Autoscan** to resume automatic scanning.

## Explore the other screens

- Enable **Digital Video**, **Control Links** or **Remote ID** in **Bench signals**. Each detected main-menu result appears in bold green with simulated RSSI in dBm and LQ. The digital and Remote ID LQ values illustrate detection consistency for the demo.
- Open **Settings → Signal Calibration**. For a video or control reference, turn off its demo source before taking the baseline. Turn it on for the signal check. The Remote ID tool uses **Listen** and **Use results**.
- Open **Signal Log** to inspect detection details or download a CSV to your computer. On browsers that allow local storage for offline files, settings, calibration references and log entries survive reload.
- To check the startup setting, choose **Settings → Start page**, then click **Restart simulated CYD**.

The simulator illustrates the controls and detection states. Use a real CYD to measure RF performance, video reception or bootloader behavior. [Scanner guide](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page) · [SignalScout source](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/tools/offline-simulator/SignalScout-Offline-Simulator.html)

The [online installer](https://vale-solutions.github.io/SignalScout/) also offers its matching [offline installer download](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Flasher.html). Both browser tools keep an offline-use option on their online page.
