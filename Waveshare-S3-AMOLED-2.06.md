**Experimental.** FPV Scout runs on the [Waveshare ESP32-S3-Touch-AMOLED-2.06](https://www.waveshare.com/esp32-s3-touch-amoled-2.06.htm) watch board from the [`amoled206-voice`](https://github.com/VALE-SOLUTIONS/FPV-Scout/tree/amoled206-voice) branch. It is not merged into `main` and has no release or offline installer. Other boards: [Board Variants](https://github.com/VALE-SOLUTIONS/FPV-Scout/wiki/Board-Variants).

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

The watch runs the same S3 Scout as the [S3-C5 dual board](https://github.com/VALE-SOLUTIONS/FPV-Scout/wiki/Board-Variants#s3-c5-dual-board): Main Menu, 2.4 GHz scanning, Control Links, Wi-Fi and Bluetooth Remote ID, Spectrum, Signal Log, pairing and Geiger sound packs.

- **2.4 GHz only on its own.** The ESP32-S3 has no 5 GHz radio. Pair an optional **C5 Mini** for 5.8 GHz video sweeps: Settings → **C5 connection**.
- **Display:** the UI is scaled to the AMOLED and kept 24 pixels in from every edge so nothing is clipped by the rounded corners. The margin is filled with the UI background and ignores touch. Portrait and landscape both work.
- **Status strip:** on every page it shows the C5 state at the left, battery voltage in the centre, and a battery bar with percentage at the right. The percentage is the AXP2101's estimate; unavailable readings show `--%`.
- **Gestures:** swipe right = Back, swipe left on Spectrum = change band, swipe up/down in Signal Log = page.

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

From `espsoup` on the `amoled206-voice` branch, with ESP-IDF 6.0.2:

```powershell
idf.py -B build-amoled206 -DIDF_TARGET=esp32s3 -DSCOUT_DUAL=ON '-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.esp32s3;sdkconfig.defaults.scout-s3;sdkconfig.defaults.scout-amoled206' build
```

Prebuilt images are in [`firmware/amoled206`](https://github.com/VALE-SOLUTIONS/FPV-Scout/tree/amoled206-voice/firmware/amoled206) on that branch. Flash them with:

```powershell
python -m esptool --chip esp32s3 -p <port> --baud 921600 --after watchdog-reset write-flash --flash-mode dio --flash-size 32MB --flash-freq 80m 0x0 bootloader/bootloader.bin 0x8000 partition_table/partition-table.bin 0x10000 fpv_scout.bin
```

USB diagnostics: `UI VOICE?`, `UI VOICE 0`, `UI VOICE 1`, `UI VOICE TEST`, `UI BATTERY`, `UI FRAME`.

## Tested so far

Flash, display, the inset layout, the battery bar, voice settings and voice playback were checked on a real watch, and the voice was confirmed to sound good. Real finger-touch feel, battery accuracy against a meter, and pairing with a C5 have not been checked. [Full notes](https://github.com/VALE-SOLUTIONS/FPV-Scout/blob/amoled206-voice/docs/amoled206.md)
