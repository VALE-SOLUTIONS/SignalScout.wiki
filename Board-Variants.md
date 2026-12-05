SignalScout runs on five hardware setups. The **RockBase NM-CYD-C5** is the released board covered by the rest of this wiki (1.19.0). The others are **experimental**: they have no release or offline installer yet.

![Five SignalScout hardware setups with release status, display controls and supported bands](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/guides/board-lineup.svg)

Conceptual silhouettes, not to scale. The S3 variants use a separate C5 for 5.8 GHz.

| Variant | Hardware | Screen and input | Bands | Status |
| --- | --- | --- | --- | --- |
| [RockBase NM-CYD-C5](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/NM-CYD-C5) | ESP32-C5, 16 MB flash, 8 MB PSRAM | 2.8" 240 × 320, resistive touch | 2.4 + 5.8 GHz | Released (1.19.0) |
| [Waveshare ESP32-C5-LCD-1.47](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-C5-LCD-1.47) | ESP32-C5HF4, 4 MB flash, no PSRAM | 1.47" 172 × 320, BOOT button + optional rotary encoder | 2.4 + 5.8 GHz | Experimental, `main` |
| [Waveshare ESP32-S3-Touch-AMOLED-2.06 watch](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-S3-AMOLED-2.06) | ESP32-S3, 32 MB flash, 8 MB PSRAM | 2.06" 410 × 502 AMOLED, capacitive touch, voice warnings | 2.4 GHz (5.8 GHz with a paired C5 Mini) | Experimental, `main` |
| [S3-C5 dual board](#s3-c5-dual-board) | Waveshare ESP32-S3-Touch-LCD-1.69 + C5 Mini | 1.69" 240 × 280, capacitive touch | 2.4 GHz on the S3, 5.8 GHz on the C5 | Experimental, `main` |
| [Headless C5 Mini](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Headless-C5-Mini) | NiceMCU ESP32-C5 Mini, 4 MB flash, no PSRAM | No screen: LED, buzzer, mouse-wheel encoder and click switch | 5.8 GHz | Experimental, `main` |

Features added on `main` since 1.19.0 that apply to the C5 boards are listed under [New on main for all boards](#new-on-main-for-all-boards).

## S3-C5 dual board

Two boards working together: a **Waveshare ESP32-S3-Touch-LCD-1.69** runs the Scout UI, 2.4 GHz scanning, Control Links and Wi-Fi/Bluetooth Remote ID, while a **C5 Mini** sweeps 5362–5945 MHz and sends sweep reports and IQ snapshots to the S3 for the analog and digital classifiers.

- **Pairing (wireless mode):** Settings → **C5 connection**. *Auto pair* accepts a nearby unpaired C5 powered within three seconds of the S3; *Confirm once* shows the C5's MAC for you to confirm. Saved pairs reconnect on later starts. **Forget paired C5** clears it.
- **Link:** wired by default: C5 TX (GPIO11) → S3 GPIO44, S3 GPIO43 → C5 RX (GPIO12), plus GND, at 921600 baud. Everything goes over the wire and neither radio transmits. Wireless (encrypted ESP-NOW) is a setting under Settings → **C5 connection** → **Connection**. Never wire anything to S3 GPIO11, which is touch SDA on the 1.69 board.
- **Status strip:** every page shows the measured S3 battery voltage (top right) and **C5 connected / paused / waiting**.
- **Touch gestures:** swipe right = Back, swipe left on Spectrum = change band, swipe up/down in Signal Log = page.
- **Sound packs:** Settings → **Geiger sound** (or Home → **Sound**) picks Classic, Cricket, Scritch, Warble or Ticking. Lower pitch means 2.4 GHz, higher pitch means 5.8 GHz.
- **Not available:** SD wallpapers and export, wired composite output, 180° flip and the colour LED (the board has none of that hardware).
- The [2.06 AMOLED watch](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Waveshare-S3-AMOLED-2.06) can take the S3's place with the same C5 Mini; its page has the wiring.

Video over the wireless link is a progressively rebuilt grayscale snapshot, not continuous video. Ready-built images are in [`firmware/s3-c5`](https://github.com/VALE-SOLUTIONS/SignalScout/tree/main/firmware/s3-c5). Full guide, build commands and USB diagnostics: [S3-C5 guide](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/s3-c5.md) · [Validation notes](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/s3-c5-validation.md)

## Updating the C5

The S3 board or the AMOLED 2.06 watch can update its C5 over the wire, or over the air in wireless mode. The C5 only accepts an update when someone asks for it on one of the two boards:

- **On the S3 or watch:** Settings → **C5 connection** → **Update C5**, then **Update**.
- **On the C5:** hold its **BOOT** button for 3 seconds while it is running. That opens a 60-second window, and the S3 or watch starts the update by itself.

Any other request is refused. The C5 Link page shows the percentage, then **C5 updated, restarting**. Keep both boards powered and stay on that page. On the bench, an 821 KB update took 72 seconds over the wire and one to one and a half minutes wirelessly.

One-time setup:

1. Flash the C5 over USB once with a current build. It gets two firmware slots; a C5 on the old layout answers **C5 needs one USB flash first**.
2. Install the S3 or watch firmware once with its full partition table, which adds a `c5fw` storage area.
3. Copy the C5 image onto the S3 or watch, and again whenever the C5 firmware changes:

```powershell
python -m esptool --chip esp32s3 -p <port> write-flash 0x310000 <c5 build>\signal_scout.bin
```

There is no automatic rollback: if a new C5 image misbehaves, reflash it over USB. [Full details](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/s3-c5.md#updating-the-c5-over-the-link)
## New on main for all boards

### Colour signal LED

When the LED is on and Scout has a signal, the RGB LED shows what it is:

| Colour | Signal |
| --- | --- |
| Yellow | Analog video |
| Orange | Digital video |
| Green | Control link (ExpressLRS or DJI-like) |
| Blue | Remote ID |

The LED flashes at random intervals like a Geiger counter: around 1 flash per second for a weak signal, up to about 30 for a strong one. On a scanner page it shows that page's signal type; elsewhere it shows the strongest threat in the order analog, digital, control, Remote ID. Strength is relative spectral contrast, not calibrated dBm.

![Colour LED key: yellow analog, orange digital, green control, blue Remote ID; flash density rises with strength](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/guides/colour-led.svg)

Colour LED behavior on `main` for supported C5 boards. The headless Mini has its own alert scheme.

### Sound, LED and screen settings

- **LED On / Off** and **Sound On / Off** in Settings are saved across restarts. Sound adds a click to each LED flash (the RockBase speaker). Boards without a buzzer show **No sound**.
- **Portrait / Landscape** and a separate **Flip** button rotate the screen in 90° and 180° steps. Touch follows the flip.

### Faster analog waterfall

The scan-page waterfall now adds a row about once a second while an analog channel is held (boards with PSRAM).
