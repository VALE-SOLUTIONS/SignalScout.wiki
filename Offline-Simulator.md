# Offline Simulator

[Open the online simulator](https://vale-solutions.github.io/SignalScout/simulator/) in Chrome or Edge, or choose its **Download for offline use** button and open the saved HTML. You can also [download the offline simulator directly](https://vale-solutions.github.io/SignalScout/SignalScout-1.21.0-Offline-Simulator.html).

Both versions use the same interactive demo, with no board, installation or network connection needed after downloading. The simulator now models the **1.21.0 interface and controls**. Choose the CYD, Waveshare 1.69 or Waveshare 1.47 display profile. The [firmware gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery) contains separate captures from the actual C renderer.

![Actual online simulator with the offline-download option](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/online-simulator.png)

![Actual browser screenshot of the offline simulator with the CYD screen and bench-signal controls](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/offline-simulator.png)

Actual browser screenshot of the 1.21.0 simulator. All signals and measurements on this page are demo data.

## Try a video scan

1. On the simulated CYD, tap **Analog Video** and wait for R4 to lock. Tap the graph to switch between the sweep and waterfall. Tap the picture to enter and exit fullscreen.
2. In **Bench signals → Analog Video**, choose a different **Band** and **Channel** to move the demo source. With **Auto rescan** enabled, the scanner waits through the sync-loss timeout and reacquires the source on its new channel. Lower **Analog LQ** below 81% to see a recheck while the source stays on the same channel.
3. Tap **Manual**, then **Channel** to choose a preset or enter a frequency. Tap **Autoscan** to resume automatic scanning.

## Explore the other screens

- Enable **Digital Video**, **Control Links** or **Remote ID** in **Bench signals**. Main-menu cards use the signal colours and retain recent demo results. Scanner readings and confidence are illustrative.
- Open **Settings → Calibration**. For a video or control reference, turn off its demo source before taking the baseline. Turn it on for the signal check. The Remote ID tool uses **Listen** and **Use results**.
- Open **Signal Log** to inspect detection details or download a CSV to your computer. On browsers that allow local storage for offline files, settings, calibration references and log entries survive reload.
- To check the startup setting, choose **Settings → Display → Start page**, then click **Restart simulated CYD**.

The simulator illustrates the controls and detection states. Use a real CYD to measure RF performance, video reception or bootloader behavior. [Scanner guide](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page) · [SignalScout source](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/tools/offline-simulator/SignalScout-Offline-Simulator.html)

The [online installer](https://vale-solutions.github.io/SignalScout/) also offers its matching [offline installer download](https://vale-solutions.github.io/SignalScout/SignalScout-1.21.0-Offline-Flasher.html). Both browser tools keep an offline-use option on their online page.

## Current settings and controls

Open **Settings** for Analog, Digital, Control, Remote ID, Display, Calibration and Alerts & Sound.

![1.21 simulator Settings hub](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/online-simulator-settings.png)

**Display** includes orientation, Flip 180, wallpaper mode, opacity and startup page, with SD/touch options where supported.

![1.21 simulator Display page](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/online-simulator-display.png)

**Alerts** includes voice, repeat timing, Detailed/Simple callouts, five click packs, screen flash, LED, volume, vibration and sensitivity according to the board. **More** opens additional rows; **Test alerts** previews them. Enable demo audio to hear the actual recorded firmware voice clips, including when offline. Vibration is shown as a status; browser click sounds approximate the packs.

![1.21 watch simulator Alerts page](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/online-simulator-alerts.png)

On touch boards: BOOT press mutes, double press dismisses/reacknowledges, hold ignores. You can also swipe left for Back, hold the screen to mute, double-tap a plot for full view, or tap video for full-screen landscape. On the LCD 1.47 use the BOOT button to change page or run its left/right actions; there is no touch access to Settings. The 1.69 profile adds battery/charging controls and PWR sleep/power-off. Press PWR again to restart after power-off, or use RST.

## Hear demo audio

Click **Enable demo audio** or **Test audio** to hear a preview. The CYD plays clicks; the watch plays its recorded voice test. For ongoing CYD clicks, use **Enable Geiger clicks** beside the audio controls or turn them on in Alerts. The audio status shows whether sound is enabled, which alert sounds are on, and whether live alerts are muted. The LCD 1.47 has no speaker or buzzer, so its audio controls are disabled.


## Physical buttons and the control guide

Use the **BOOT**, **RST**, and (on the watch) **PWR** buttons on the board frame.
These are timed buttons: press with a mouse or finger, or focus one and use
**Space / Enter**. The guide below the device stays visible as you scroll and
updates for the selected board and current screen.

- **Touch boards:** tap BOOT to mute/unmute; press twice within **0.4 s** to
  dismiss for five minutes or reacknowledge; hold **0.8 s** to ignore the last alert.
- **LCD 1.47:** tap BOOT for the next page; hold **0.7 to 2 s**, then release for
  the left action; hold **2 s** for the right action. The guide names these actions
  for the current page. There is no touchscreen.
- **Watch PWR:** tap for display sleep/wake. Hold **3 s** to power off; release
  during the countdown to cancel. **Press PWR while off to start again.**
- **RST:** restart the simulated device while keeping saved settings.

On touch boards, swipe up/down to change pages, swipe left for Back (or open the
detected signal from Main), and hold still on the display for **1.5 s** to
mute/unmute. In Signal Log, vertical drags scroll entries. A touch marker and
highlight show where you pressed; a swipe or hold does not also tap that control.

Board frames illustrate the devices and display proportions; they are not
mechanical drawings. Browser timing and demo signals remain illustrative.

![Watch simulator with timed hardware buttons and its persistent control guide](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/simulator-watch-controls.png)
