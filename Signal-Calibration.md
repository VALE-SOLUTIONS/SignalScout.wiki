# Signal Calibration

Use a known signal on your bench to record how your CYD receives it. Scout saves one reference per tool and displays it alongside the next measurement. The scanner uses its existing detection thresholds.

## 1. Open the tools

From the scanning main menu, tap **Settings**, then **Calibration**. Choose **Analog Video**, **Digital Video**, **Control Links** or **Remote ID**.

![1.21 Settings hub with the Calibration tile](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-settings.png)

![Four tools in the Signal Calibration menu](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-calibration.png)

## 2. Measure analog video

1. Switch off your analog video source and tap **Measure baseline**. Let Scout complete three sweeps.
2. Power on a source on a known preset. Tap **Check signal** and wait for the sync and picture checks.
3. Review the detected channel, PAL or NTSC format, sync quality (LQ) and picture row coverage. Scout requires confirmed sync and at least 80% row coverage before it offers a reference to save.
4. Tap **Save reference**. Tap **Run again** for a new measurement, or **Back** to return to the tool list.

![Analog calibration review showing frequency, format, LQ and picture row coverage](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-analog-calibration.png)

## 3. Measure digital video

1. Choose **Digital Video**. With your test source off, tap **Measure baseline**.
2. Turn the source on and wait for it to link to its receiver. Tap **Check signal**.
3. Review the estimated center frequency and rise over the baseline. Scout looks for repeatable activity at least 6 dB above the quiet reading and checks for analog sync before offering an **Unclassified RF** reading. A family label is an experimental match.
4. Tap **Save reference** if the result corresponds to the source you switched on. If the tool finds no usable signal, turn the source off and measure the baseline again.

## 4. Measure a control link

1. Choose **Control Links**. With your test controller off, tap **Measure baseline**.
2. Turn on one known 2.4 GHz controller and tap **Check signal**. The tool looks for supported ExpressLRS or DJI-like timing.
3. Review the match, receiver power and waveform quality, then tap **Save reference**. Repeatability is based on the receiver's measurements. It does not measure the aircraft's packet delivery.

## 5. Check a Remote ID broadcast

1. Choose **Remote ID** and power your test beacon in its normal bench mode.
2. Tap **Listen** and wait for the expected transport. Scout shows Wi-Fi and Bluetooth observations separately.
3. Tap **Use results** to review the observed transport and received strength, then tap **Save reference**. If the expected transport never appears, check that the beacon is broadcasting and try listening again.

![Remote ID calibration review with transport readouts and Save reference](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-rid-calibration.png)

The sample screenshots use firmware-rendered fixtures. The first three tools measure levels relative to the receiver and local baseline. Use the same antenna, placement and bench setup when comparing runs. **Back** cancels an in-progress measurement and releases the receiver.

[Settings and Wallpapers](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Settings-and-Wallpapers) · [Validation and Limitations](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Validation-and-Limitations)
