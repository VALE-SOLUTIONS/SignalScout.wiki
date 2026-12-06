## Auto and Manual

- **Auto** checks all 48 presets before choosing candidates. It shortlists up to three based on centered RF strength, compares their sync signals, and may choose a nearby preset if it decodes more clean rows. Read the actual frequency alongside the preset name, since channels can overlap.
- **Manual** holds the current channel. Use the arrows, open the channel picker or enter a frequency. [Channels and Manual Tuning](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Channels-and-Manual-Tuning)
- **Auto scan** starts a new sweep with every preset eligible. **Continue** skips the previous held frequency and frequencies within 10 MHz for the next ranking.

![Firmware Video Link Scanner during a preset sweep](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-scanning.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement.

## Watch the picture

The analog preview uses grayscale PAL or NTSC samples. After the receiver finds sync and collects enough rows, the picture appears beneath the graph. Brief sync gaps retain the last picture while the decoder tries to recover. Weak or noisy input can cause visible lines, text movement or held rows. For a bench comparison, tune to the source's exact frequency in Manual.

Tap the picture to enter fullscreen. The scanner hides its buttons and leaves a transparent frequency, RSSI and LQ readout. Portrait preserves the picture's proportions. Landscape fills the screen. Tap again to return to the scanner.

![Analog video preview in landscape](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-video-found-landscape.png)

## Read the lock

- **Channel and frequency** identify the tuned preset or the manually entered frequency.
- **Format** shows the detected analog timing when available.
- **RSSI** shows the received peak relative to the sweep reference floor, in dB.
- **LQ** is the share of recent valid-sync checks, up to 16 observations.

The status moves through **Recovering** and **Sync lost** as sync remains absent. With **Auto rescan** on, five seconds without qualifying sync starts a new sweep from either an automatic or manual lock. Turn the option off in Settings to keep a specific frequency while working on your source.

The scanner also rechecks a held Auto channel when LQ stays low while sync is still present. Scout keeps the last picture visible and compares the held channel with up to three alternatives ranked by signal strength. It switches when another confirmed video signal shows a clear improvement. [Rechecking example](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Scan-All-and-Start-Page#5-when-analog-lq-drops)

![Video Link Scanner showing lost video sync while retaining its last picture](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-sync-lost.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement.

## Digital video activity

**Digital signal** is an unconfirmed wideband RF alert. It can include Wi-Fi or other transmitters. **Likely DJI O4** and **Likely Avatar** are experimental timing matches. A **Medium confidence** label means timing evidence repeated, and is qualitative. Digital checks cover part of the 5.8 GHz scan and display activity and estimated frequency. Confirmed analog video takes priority. The current release displays analog pictures and uses digital detections for alerts.

[Digital alert coverage](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.21.0/docs/scanner.md#digital-rf-alerts-in-1129) · [Validation and Limitations](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Validation-and-Limitations)
