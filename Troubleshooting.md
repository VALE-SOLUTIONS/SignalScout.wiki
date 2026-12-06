## USB and installation

| Symptom | What to try |
| --- | --- |
| No port in the browser | Use a data-capable cable on the native ESP32 USB-C port. Close other serial tools and reopen the HTML in desktop Chrome or Edge. |
| Automatic bootloader entry fails | Hold **BOOT**, tap **RESET**, then release **BOOT** after about two seconds. A blank LCD is expected. Use **Manual connection** in the installer. |
| Board still boots into old firmware | Confirm that all three images were written and verified when migrating from a different partition map. |
| Port disappears after the write | Check that each image was verified. Press **RESET** with **BOOT** released and check the device screen. |
| Installer rejects the board | Check the board label, chip and flash size. The stock installer requires an unsecured, unencrypted download configuration. |
| Touch is offset after rotating | Select **Calibrate touch** in Settings. Briefly hold each target and release before the next one. |

[Installation and Recovery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery)

## Analog and digital reception

| Symptom | What to try |
| --- | --- |
| Auto chooses a nearby preset | Check the actual MHz on the transmitter. Some presets overlap and an adjacent preset can decode the same feed. Use Manual with the exact frequency for the bench. |
| Picture takes time to appear | Wait for qualifying sync and enough picture rows. A steady source and clear reception help the preview fill. |
| Picture streaks, bumps or holds | Try Manual at the source frequency. Check the source with its usual receiver, then compare signal strength, sync and LQ on Scout. |
| Scanner keeps leaving your bench channel | Turn **Auto rescan** off in Settings while testing. Turn it on again for automatic reacquisition. |
| Digital signal has no brand label | Wideband RF gets a generic alert when the available evidence cannot confirm a supported timing family. Digital activity can include Wi-Fi. |
| No Remote ID entry | Leave RemoteID Check open for several seconds. Verify that your test device is broadcasting normally over a supported transport. The radio alternates listening windows. |

[Video Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Video-Link-Scanner) · [RemoteID Check](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/RemoteID-Check)

![Firmware scanner error-state example](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-error.png)

A firmware-rendered error-state example from 1.21.0. Use the visible error message and the steps above when reporting a problem.

## microSD and exports

| Symptom | What to try |
| --- | --- |
| SD mount error | Reseat the card and verify that Windows or another card reader sees FAT32 or exFAT. |
| Image does not appear | Use `/wallpapers`, choose **Next image**, check the reported result and make sure the mode is MAIN or ALL. Try a small PNG first. |
| Save to SD fails | Check that the card mounts, has free space and can be written. Retry the export. The active log remains when export fails. |

## Diagnostics to include in a report

Record the board model, firmware version, screen or mode, selected frequency if applicable, and the steps that reproduce the issue. The read-only USB command `SCOUT?` reports status, scan time, sync, video row coverage and capture errors. `WALLPAPER?` reports the last wallpaper load result. Review logs for private data before attaching them. Share a short excerpt describing the issue and keep full-flash backups private.

[Open a GitHub issue](https://github.com/VALE-SOLUTIONS/SignalScout/issues)
