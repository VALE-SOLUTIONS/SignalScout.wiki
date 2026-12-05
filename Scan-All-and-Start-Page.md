These steps are for the **SignalScout 1.19.0**. The screenshots come from the firmware renderer. The example signals and video are simulated.

![Menu navigation map for analog, digital, control link and Remote ID result cards](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/guides/screen-map.svg)

The two video result cards lead to the same Video Link Scanner.

## 1. Open the Main Menu

SignalScout opens the scanning main menu by default. If you previously chose a different start page, tap **Back** to get here. The four cards show scanner results. **Spectrum**, **Settings**, **Signal Log** and **Composite** open the other pages.

![Scanning main menu with four result cards and shortcuts to every other page](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-menu.png)

## 2. Let the receiver cycle through its checks

The line under **SignalScout** shows the current check. The CYD takes turns sweeping analog video, checking digital activity, sweeping control links and listening for Remote ID over Wi-Fi and Bluetooth. A result can take more than one cycle. The cards retain recent results as the radio moves on to the next check.

![Main menu with example analog, digital, ELRS and Remote ID results](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-all-results.png)

## 3. Tap a result or a shortcut

| Card | What opens |
| --- | --- |
| **Analog Video** | Video Link Scanner. It verifies a recent result on its detected preset in Auto, then starts a full sweep if it cannot confirm the signal. |
| **Digital Video** | Video Link Scanner tuned to the estimated frequency, with the most recent alert when available. |
| **Control Links** | Control Link Scanner with the latest available ELRS or DJI-like readings. |
| **Remote ID** | RemoteID Check with recent reports when available. |

The cards also work as shortcuts when there is no recent detection. The dedicated page takes over the radio when opened. **Back** returns to the scanning main menu.

![Video Link Scanner after verifying an example R4 result](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-all-analog-result.png)

![RemoteID Check showing a simulated Bluetooth report](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-all-remote-result.png)

## 4. Choose the startup page

1. Tap **Settings** below the scanner cards.
2. Find **Start page** near the bottom in portrait, or next to **Auto rescan** in landscape.
3. Tap **Start page** until it shows the screen you want. For example, tap once from **Main Menu** to choose **Video Scan**.
4. Press **RESET** with **BOOT** released to check the selection.

![Portrait Settings with Start page set to Video Scan](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-start-page.png)

![Landscape Settings with Start page beside Auto rescan](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-start-page-landscape.png)

The choices are **Main Menu**, **Video Scan**, **Control Links**, **Remote ID**, **Spectrum**, **Signal Log** and **Settings**. Each choice saves automatically. **Main Menu** is the default. A saved startup choice from 1.18.0 still works, with both **Scan All** and **Main Menu** now opening the scanning menu.

## 5. When analog LQ drops

Keep **Auto rescan** on to let an Auto lock reconsider its channel. If LQ stays at or below 81% for at least 600 ms and video sync is still arriving, the scanner shows **Rechecking**. It keeps the last picture on screen while comparing the current channel with up to three alternatives from a fresh RSSI sweep.

It switches only when another confirmed signal has meaningfully steadier sync or cleaner picture rows. Equivalent challengers are ranked by RSSI. A ten-second cooldown limits repeat checks. For a frequency you want to monitor yourself, select it in Manual.

![Analog preview holding the last picture during a channel recheck](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-rechecking.png)

[Video Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Video-Link-Scanner) · [Control Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Control-Link-Scanner) · [RemoteID Check](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/RemoteID-Check)
