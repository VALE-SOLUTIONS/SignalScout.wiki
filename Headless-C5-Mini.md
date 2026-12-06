A pocket SignalScout with no screen. A **NiceMCU ESP32-C5 Mini** sweeps 5362–5945 MHz (the 5.8 GHz FPV band) and reports the strongest signal above the noise floor with its LED and a buzzer. A mouse-wheel encoder sets the alert threshold and a mouse click switch mutes. Receive-only: the radio never transmits.

**Firmware 1.21.0-headless: experimental; hardware testing is on standby.** An earlier build was bench-tested on USB power (2 December 2026): it boots and scans with the LED heartbeat, and the wheel ticks a 9 mm active buzzer. Not yet checked: alerts on a real 5.8 GHz transmitter, mute, the battery and the external WS2812 LEDs.

## Parts

- NiceMCU ESP32-C5 Mini (ESP32-C5HF4, 4 MB flash, no PSRAM, no battery charger)
- 3-pin mechanical mouse-wheel encoder (A, common, B)
- 2-pin mouse click switch, pins one header position apart
- Active buzzer, 3–5 V (one that beeps steadily on 3 V, not one that only clicks)
- Optional: JHEMCU LED/buzzer board (GND, +5V, LED, BZ−) for four WS2812 LEDs

## Wiring (USB power)

C5 Mini header, top to bottom. Left: IO0, IO1, IO2, IO3, IO4, RST, 3v3, GND, vin. Right: IO15, IO14 (TX), IO12 (RX), IO10, IO9, IO8, IO7, IO6, IO5.

| Part | C5 Mini pin | Notes |
| --- | --- | --- |
| Encoder A / common / B | IO10 / IO9 / IO8 | Plugs straight onto three neighbouring pins. The firmware drives IO9 low as the common. |
| Click switch | IO7 and IO5 | Plugs over IO6. IO7 is driven low as ground; IO5 reads the switch. |
| Buzzer + | 3v3 | Not vin: the buzzer's − leg sits straight on a pin, which must never see 5 V. |
| Buzzer − | IO3 | Open drain at full drive strength; low sounds it. |
| IO4 | GND | Keeps the battery reading off while there is no battery. |
| JHEMCU LED (optional) | IO0 | Only in the WS2812 build. The default build uses the board's own LED (IO23). |

Power comes from the C5 Mini's USB-C. A GPIO pin can sink about 20–28 mA, enough for a small active buzzer. If the buzzer is weak or the board resets when it clicks, switch it with an N-MOSFET (AO3400) instead.

A battery version (1S Li-ion through a protected TP4056 charger into vin, with a divider on IO4) is written up in the [repository guide](https://github.com/VALE-SOLUTIONS/SignalScout/blob/main/docs/headless-c5mini.md) but not yet tested.

## Controls

| Action | Result |
| --- | --- |
| Turn the wheel | Alert threshold ±2 dB (6–30 dB above the noise floor, default 10), with a tick per step unless muted |
| Click | Mute or unmute the buzzer |
| Hold 0.8 s | Battery level (nothing on USB power) |

Threshold and mute are saved 2 seconds after the last change.

## What the LED and buzzer mean

- **Signal above the threshold:** the LED flashes with each buzzer click, and the clicks speed up as the signal gets stronger, from 2 to 30 a second. The LED keeps flashing when muted.
- **Wheel turned or click pressed:** the LED stays lit while the change shows.
- **Nothing found:** one short blink every 3 seconds.

With four external WS2812 LEDs, signals show as a green-to-red bar (one more LED per 6 dB), the threshold in blue, and mute as a purple or white flash.

## Build and flash

The [online installer](https://vale-solutions.github.io/SignalScout/) and [offline download](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Flasher.html) include this experimental firmware. Select **NiceMCU ESP32-C5 Mini (headless)** and enter BOOT + RESET download mode before connecting. The package uses the onboard LED; build from source for optional external WS2812 LEDs.

To compile your own firmware:

Current `main` keeps editable source in `firmware-src/`; v1.21.0 and earlier tags retain `espsoup/`. Use the build guide from the checkout you are building.


```powershell
.\idf.ps1 <repo>\firmware-src -B build-headless -DIDF_TARGET=esp32c5 -DSCOUT_DUAL=ON -DSDKCONFIG=build-headless/sdkconfig "-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.defaults.esp32c5;sdkconfig.defaults.scout-c5;sdkconfig.defaults.scout-headless" build
```

For the four external LEDs, also set `CONFIG_SCOUT_HEADLESS_WS2812=y`.

The USB console is off, so the board prints nothing, and a running board ignores the automatic reset when flashing. To flash, put it in download mode first: hold **BOOT**, tap **RST**, release **BOOT**.

## Limits

- 5.8 GHz only, and it reports only the strongest signal, not its channel or type.
- Strength is relative contrast above the noise floor, not calibrated dBm.
