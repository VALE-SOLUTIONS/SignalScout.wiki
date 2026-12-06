## What was checked for v1.21.0

- All four C5 board firmware packages compiled from the current personal-build feature baseline.
- Embedded custom wallpaper was excluded from every package.
- The connected CYD and C5 Touch LCD 1.69 were backed up, flashed, independently write-verified, and boot-checked as 1.21.0 ready with wallpaper Off.
- Display builds are Stable (user-reported), per the user's instruction. New exact RF/audio/touch checks remain separate from that designation.
- Release checks cover the four-board online/offline installer, package integrity, deployment preflight and live download verification.
- The headless Mini remains experimental; its hardware testing is on standby.

## What was checked for v1.19.0

- The release application matches the app write-verified on the RockBase CYD byte for byte.
- The CYD calibrated a live analog bench feed and returned to scanning with zero reported capture errors. The revised digital measurement rejected a persistent analog feed.
- Host tests exercised saved references and simulated positive measurements for digital video, control links and Remote ID. Live positive calibration checks for those three tools remain open.
- The offline HTML worked in Chrome with networking disabled. Simulated serial tests covered device checks, backup, verified writes and write-failure recovery.

## Earlier v1.17.0 checks

- The standard release application was written to the RockBase CYD and verified against the flashed bytes. During the post-flash analog bench check, all 118 source rows were filled with zero reported capture errors.
- Fullscreen entry and exit were exercised on the CYD. Host tests checked the overlay, touch navigation and both orientations.
- A live analog entry survived restart. The board saved it to the microSD card as a numbered CSV and cleared the active log after the successful export.
- The public source rebuilt successfully. The partition table matched byte for byte. The application and bootloader matched apart from build metadata.
- The offline HTML loaded in Chrome with networking disabled. Simulated serial tests exercised chip and flash-size checks, backup verification, write verification and failure recovery. Native USB bootloader entry was also exercised with the CYD.

## Interpret bench results

| Mode | Evidence and limits |
| --- | --- |
| Analog FPV | Live bench reception and host PAL/NTSC tests cover sync and picture placement. The preview assembles rows from finite captures. Image stability and scan time depend on the source, reception and nearby signals. |
| Digital video | Host tests cover synthetic DJI O4 and Avatar timing and general wideband activity. Family labels remain experimental. |
| Control link | A RadioMaster T8L produced a likely ELRS alert. The DJI-like timing detector still needs a live linked-controller validation. |
| Remote ID | Bluetooth reception and returning to analog video were checked on the CYD. Host tests cover Wi-Fi Beacon, Wi-Fi NAN and Bluetooth formats. Live discovery depends on the broadcast and listening window. |
| Composite Bench | Preview, sample generation and timing were tested. External monitor lock and actual voltage levels still need a physical check. |

The UI screenshots use simulated signals to show layout. Spectrum and signal readouts are mode-specific relative measurements. Bench results apply to the tested setup.

[Full hardware and regression validation record](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.19.0/docs/validation.md)
