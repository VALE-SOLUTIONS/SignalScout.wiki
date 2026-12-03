**Experimental.** SignalScout runs on the [Waveshare ESP32-S3-Touch-AMOLED-2.06](https://www.waveshare.com/esp32-s3-touch-amoled-2.06.htm) watch board from the `main` branch. It has no release or offline installer yet. Other boards: [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants).

## Hardware

| Part | Detail |
| --- | --- |
| Chip | ESP32-S3 (2.4 GHz radio only) |
| Memory | 32 MB flash, 8 MB PSRAM |
| Display | 2.06" 410 × 502 CO5300 QSPI AMOLED |
| Touch | FT3168 capacitive |
| Audio | ES8311 codec and speaker |
| Power | AXP2101 PMU with battery voltage and charge estimate |
| Storage | microSD slot (not used by Scout yet) |

## What it does

The watch runs the same S3 Scout as the [S3-C5 dual board](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants#s3-c5-dual-board): Main Menu, 2.4 GHz scanning, Control Links, Wi-Fi and Bluetooth Remote ID, Spectrum, Signal Log, pairing and Geiger sound packs.

- **2.4 GHz only on its own.** The ESP32-S3 has no 5 GHz radio. Add an optional C5 board (XIAO ESP32-C5, NiceMCU C5 Mini or C5 SuperMini) for 5.8 GHz: wired by default, or paired wirelessly. See [Wiring a C5 receiver](#wiring-a-c5-receiver).
- **Display:** the UI is scaled to the AMOLED and kept 24 pixels in from every edge so nothing is clipped by the rounded corners. The margin is filled with the UI background and ignores touch. Portrait and landscape both work.
- **Status strip:** on every page it shows the C5 state at the left, battery voltage in the centre, and a battery bar with percentage at the right. The percentage is the AXP2101's estimate; unavailable readings show `--%`.
- **Gestures:** swipe right = Back, swipe left on Spectrum = change band, swipe up/down in Signal Log = page.

## Wiring a C5 receiver

The watch talks to its C5 over a wire by default. Sweeps, video snapshots and firmware updates all go over it, and neither board transmits: both radios only receive. Wireless is still available as a setting (below).

![C5 receiver to AMOLED 2.06 wiring](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/c5-to-amoled206-wiring.svg)

The watch has no GPIO header, so solder to Waveshare's reserved debug pads on the back. Unplug USB and the battery first.

| C5 board | C5 pin | Watch pad |
| --- | --- | --- |
| Seeed XIAO ESP32-C5 | D6 (TX, GPIO11) | U0RXD (GPIO44) |
| Seeed XIAO ESP32-C5 | D7 (RX, GPIO12) | U0TXD (GPIO43) |
| NiceMCU C5 Mini or C5 SuperMini | TX (GPIO11) | U0RXD (GPIO44) |
| NiceMCU C5 Mini or C5 SuperMini | RX (GPIO12) | U0TXD (GPIO43) |
| any | GND | GND |

- **All three wires are needed.** The watch sends requests down GPIO43; the C5 answers on GPIO11.
- **Power the C5 separately:** its own USB, a small LiPo on the XIAO's battery pads, or the C5 Mini's 5V/VIN. On the bench a XIAO wired to the watch's VCC3V3 pad did not start, with or without the watch battery. Don't use the VBUS pad either; it is only live while the watch is on USB.
- **Flash the C5 once over USB** with a current receiver build (two app slots, USB console off). After that it can be updated over the wire.
- **Switching to wireless:** Settings → **C5 connection** → **Connection**. Both boards restart. Holding the C5's BOOT for 10 seconds forces it back to wireless if it has no wire.

Bench results (XIAO on its own USB power): the wired link stayed up with steady sweeps, full-size video snapshots worked even while the watch listened for Remote ID, and an 821 KB update over the wire took 72 seconds. The XIAO pinout is from the [Seeed wiki](https://wiki.seeedstudio.com/xiao_esp32c5_getting_started/); the watch pads are from [Waveshare's documentation](https://docs.waveshare.com/ESP32-S3-Touch-AMOLED-2.06). [Full details](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/s3-c5.md#wired-link-default)

The watch can also update its C5: [Updating the C5](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants#updating-the-c5).
## Voice warnings

Optional spoken callouts: Home → **Sound** (or Settings → **Geiger sound**) → **Voice Off / On**. **Test** plays a sample even while voice is off. Voice is off on a fresh install and the choice is saved.

| Callout | When |
| --- | --- |
| Critical battery | 3.25 V or lower (repeats at most every 30 s) |
| Low battery | 3.40 V or lower |
| C5 lost | A paired C5 has been missing for 3 s or more |
| Analog video | Confirmed analog video |
| Digital video | Digital radio activity |
| Control link | Control-link activity |
| Remote ID | Recent Remote ID reports |

Other callouts repeat at most once a minute each. Speech takes priority over Geiger clicks, and extra requests are dropped rather than queued up. The clips were made on a PC with the Kokoro neural voice (`af_heart`) and are stored in the firmware, so playback is fully offline. Nothing is recorded from the microphone.

The callouts report what the receiver observed. They are not a threat, identity, range or bearing assessment, and the watch is not a flight instrument or safety system.

## Not available yet

- microSD wallpapers and Signal Log export (the slot is present but not enabled)
- Wired composite output
- 5.8 GHz without a paired C5
- The 180° flip and colour signal LED from the C5 boards

## Build and flash

Save and verify a full 32 MB backup of the watch first; the factory app is replaced. Do not flash the 1.69" S3 image to this board.

From `espsoup`, with ESP-IDF 6.0.2:

```powershell
idf.py -B build-amoled206 -DIDF_TARGET=esp32s3 -DSCOUT_DUAL=ON '-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.esp32s3;sdkconfig.defaults.scout-s3;sdkconfig.defaults.scout-amoled206' build
```

Prebuilt images are in [`firmware/amoled206`](https://github.com/VALE-SOLUTIONS/SignalScout/tree/main/firmware/amoled206). Flash them with:

```powershell
python -m esptool --chip esp32s3 -p <port> --baud 921600 --after watchdog-reset write-flash --flash-mode dio --flash-size 32MB --flash-freq 80m 0x0 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 signal_scout.bin
```

USB diagnostics: `UI VOICE?`, `UI VOICE 0`, `UI VOICE 1`, `UI VOICE TEST`, `UI BATTERY`, `UI FRAME`.

## Tested so far

Flash, display, the inset layout, the battery bar, voice settings and voice playback were checked on a real watch, and the voice was confirmed to sound good. A XIAO C5 was tested wired and wireless, including firmware updates over both. Real finger-touch feel and battery accuracy against a meter have not been checked. [Full notes](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/amoled206.md)
