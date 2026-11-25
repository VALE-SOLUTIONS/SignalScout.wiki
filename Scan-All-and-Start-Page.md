These steps are for the **FPV Scout 1.18.0 bench build**. The screenshots come from the firmware renderer. The example signals and video are simulated.

## 1. Open Scan All

From Video Link Scanner, tap **Back** to reach the main menu. Tap **Scan All** at the top, below **Signal Log** in portrait orientation.

![Main menu with Scan All beneath Signal Log](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/FPV-Scout/images/1.18.0/scout-menu.png)

## 2. Let the receiver cycle through its checks

The line under **Scan All** shows the current check. The CYD takes turns sweeping analog video, checking digital activity, sweeping control links and listening for Remote ID over Wi-Fi and Bluetooth. It uses one radio, so a result can take more than one cycle. The cards keep recent results as it moves to the next check.

![Scan All with example analog, digital, ELRS and Remote ID results](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/FPV-Scout/images/1.18.0/scout-all-results.png)

## 3. Tap the result you want to inspect

| Card | What opens |
| --- | --- |
| **Analog video** | Video Link Scanner. A recent result opens in Manual on the detected preset, then reacquires the signal. |
| **Digital video** | Video Link Scanner. A recent result opens on the estimated frequency and shows the alert. |
| **Control links** | Control Link Scanner with the latest available ELRS or DJI-like readings. |
| **Remote ID** | RemoteID Check with recent reports when available. |

The cards remain shortcuts when there is no recent detection. After opening a dedicated scanner, that screen takes over the radio. For example, the analog preview can use the radio without Scan All interruptions.

![Video Link Scanner after selecting the R4 result. The grayscale bars are simulated.](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/FPV-Scout/images/1.18.0/scout-all-analog-result.png)

![RemoteID Check showing a simulated Bluetooth report after selecting Remote ID](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/FPV-Scout/images/1.18.0/scout-all-remote-result.png)

## 4. Choose the startup page

1. Tap **Back** to go to the main menu, then open **Settings**.
2. Find **Start page** at the bottom in portrait, or next to **Auto rescan** in landscape.
3. Tap **Start page** until it shows the screen you want. In this example, tap once from **Video Scan** to select **Scan All**.

![Portrait Settings with Start page set to Scan All](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/FPV-Scout/images/1.18.0/scout-start-page.png)

![Landscape Settings with Start page beside Auto rescan](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/FPV-Scout/images/1.18.0/scout-start-page-landscape.png)

**Start page** cycles through **Video Scan**, **Scan All**, **Main Menu**, **Control Links**, **Remote ID**, **Spectrum**, **Signal Log** and **Settings**. Each selection saves automatically. **Video Scan** is the factory default.

## 5. Restart to check the selection

Press **RESET** with **BOOT** released. After startup, the board opens the selected page. Choose **Video Scan** again if you want the dedicated video scanner at startup.

![Scan All starting a new analog sweep with empty result cards](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/FPV-Scout/images/1.18.0/scout-all-start.png)

[Video Link Scanner](https://github.com/VALE-SOLUTIONS/FPV-Scout/wiki/Video-Link-Scanner) · [Control Link Scanner](https://github.com/VALE-SOLUTIONS/FPV-Scout/wiki/Control-Link-Scanner) · [RemoteID Check](https://github.com/VALE-SOLUTIONS/FPV-Scout/wiki/RemoteID-Check)
