SignalScout targets **ESP32-C5 boards only**. There are four C5 variants. The **RockBase NM-CYD-C5** is the released board (1.19.0); the other three are experimental source builds.

| C5 variant | Memory | Screen and controls | Bands | Installation |
| --- | --- | --- | --- | --- |
| [RockBase NM-CYD-C5](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/NM-CYD-C5) | 16 MB flash, 8 MB PSRAM | 2.8" 240 × 320, resistive touch | 2.4 + 5.8 GHz | Released 1.19.0; online or offline installer |
| [Waveshare ESP32-C5-Touch-LCD-1.69](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-Touch-LCD-1.69) | 16 MB flash, 8 MB PSRAM | 1.69" 240 × 280, capacitive touch, speaker, PWR key, LiPo gauge | 2.4 + 5.8 GHz | Experimental; board-specific source build |
| [Waveshare ESP32-C5-LCD-1.47](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-LCD-1.47) | 4 MB flash, no PSRAM | 1.47" 172 × 320, BOOT button or optional encoder | 2.4 + 5.8 GHz | Experimental; board-specific source build |
| [Headless C5 Mini](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Headless-C5-Mini) | 4 MB flash, no PSRAM | No screen; LED, buzzer, wheel and click switch | 5.8 GHz | Experimental; headless source build |

**The online and offline installers flash the NM-CYD-C5 image only.** Another board having the same chip or flash size does not make its display and pinout compatible. Use the matching board guide.

## Released NM-CYD-C5 interface

![NM-CYD-C5 main menu rendered by the 1.19.0 firmware with demo signals](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.19.0/scout-menu.png)

Actual firmware UI render with simulated signals. This is the NM-CYD-C5 interface, not a screenshot of the smaller Waveshare boards. The headless Mini has no display.

## New on main for C5 boards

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

- **LED On / Off** and **Sound On / Off** in Settings are saved across restarts. Sound adds a click to each LED flash (the RockBase speaker). Boards without a buzzer show **No sound**.
- **Portrait / Landscape** and a separate **Flip** button rotate the screen in 90° and 180° steps. Touch follows the flip.

### Faster analog waterfall

The scan-page waterfall now adds a row about once a second while an analog channel is held (boards with PSRAM).
