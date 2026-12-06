SignalScout targets **ESP32-C5 boards only**. There are four C5 variants. All three display boards use the latest **1.21.0** stable personal-build baseline (user-reported), without embedded custom wallpaper. Headless uses **1.21.0-headless** and remains experimental. Both the online and offline installers include all four board selections.

| C5 variant | Memory | Screen and controls | Bands | Installation |
| --- | --- | --- | --- | --- |
| [RockBase NM-CYD-C5](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/NM-CYD-C5) | 16 MB flash, 8 MB PSRAM | 2.8" 240 × 320, resistive touch | 2.4 + 5.8 GHz | Stable 1.21.0; online or offline installer |
| [Waveshare ESP32-C5-Touch-LCD-1.69](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-Touch-LCD-1.69) | 16 MB flash, 8 MB PSRAM | 1.69" 240 × 280, capacitive touch, speaker, PWR key, LiPo gauge | 2.4 + 5.8 GHz | Stable 1.21.0 (user-reported); select this board |
| [Waveshare ESP32-C5-LCD-1.47](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-LCD-1.47) | 4 MB flash, no PSRAM | 1.47" 172 × 320, BOOT button or optional encoder | 2.4 + 5.8 GHz | Stable 1.21.0 (user-reported); select this board |
| [Headless C5 Mini](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Headless-C5-Mini) | 4 MB flash, no PSRAM | No screen; LED, buzzer, wheel and click switch | 5.8 GHz | Experimental; select Headless C5 Mini in either installer |

**Select your exact board model before connecting.** The [online installer](https://vale-solutions.github.io/SignalScout/) downloads that board’s verified package; its [offline download](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Flasher.html) bundles all four. The selector updates the flash size, backup size, image offsets and download-mode instructions. Matching chip or flash size alone cannot identify the display or pinout. The user reports the personal-build line stable. The CYD and C5 Touch LCD 1.69 were flashed, write-verified and boot-checked on 1.21.0 with wallpaper Off. Headless remains on standby for hardware testing.

## Released NM-CYD-C5 interface

Exact hardware confirmations remain tied to image hashes. The user requested a
**Stable (user-reported)** designation for this personal-build line instead of
automatic Testing pending labels. That designation does not claim a new physical
RF test of each rebuild. Headless remains experimental.

![NM-CYD-C5 main menu rendered by the 1.21.0 firmware with demo signals](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-menu.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement. This image uses the NM-CYD-C5 layout. The [gallery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery) includes separate 240 × 280 and 172 × 320 Waveshare renders. The headless Mini has no display.

## Current C5 firmware features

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

- **Settings → Alerts & Sound** opens the board-specific LED, Geiger clicks, sound pack, voice, screen flash, vibration and sensitivity controls. Only supported rows appear. Choices save across restarts; **Test alerts** previews them.
- **Settings → Display** contains **Orientation**, **Flip 180**, **Wallpaper**, **Button opacity**, **Start page** and touch calibration where supported.

### Faster analog waterfall

The scan-page waterfall now adds a row about once a second while an analog channel is held (boards with PSRAM).
