## Install from the browser

1. Confirm the board label says **RockBase NM-CYD-C5**. This release expects 16 MB flash and 8 MB PSRAM.
2. Choose an installer in desktop Chrome or Edge: open the [online installer](https://vale-solutions.github.io/SignalScout/) to load the firmware over the internet, or [download the offline installer](https://github.com/VALE-SOLUTIONS/SignalScout/releases/latest/download/SignalScout-Offline-Flasher.html) and open the saved file. The online installer verifies the hosted firmware before enabling installation; the offline file bundles firmware and flashing tools.
3. Close serial monitors and other flashers. Connect the native ESP32 USB-C port with a data cable.
4. Click **Connect board** and select the native USB serial device. The page attempts to enter the bootloader and checks the ESP32-C5, flash size and security state.
5. Choose **Save 16 MB backup** to keep a verified copy of the current flash. Store it privately. The backup can contain settings and other private data. The microSD card and eFuses are outside the flash backup.
6. Choose **Install SignalScout**. Leave the board connected through write and verification.
7. Press **RESET** after the page reports success. Complete touch calibration if prompted. The board opens Video Link Scanner in Auto.

![Online installer showing the NM-CYD-C5 firmware target and C5-only variants](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/online-installer.png)

Actual online-installer page after downloading and checking its firmware. No board is connected in this screenshot.

![Offline installer showing its bundled firmware and the manual connection option](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/offline-installer.png)

Actual offline-installer page. Both installers use the NM-CYD-C5 image.

## Enter download mode manually

1. Hold **BOOT**.
2. Press and release **RESET**, keep **BOOT** held for about two seconds, then release it.
3. A blank LCD is expected while the chip is in download mode. Expand **Manual connection** in the installer and choose **Connect in download mode**.
4. If the native port still fails to appear, disconnect all power, reconnect the native USB cable and repeat the sequence.

## Flash layout and updates

| Image | Address |
| --- | --- |
| Bootloader | `0x2000` |
| Partition table | `0x8000` |
| SignalScout factory application | `0x20000` |

Write all three images when installing on stock firmware or migrating from the old dual-app partition map. An app-only update is appropriate for a board with the verified standalone Scout layout. The standard installer writes the sectors for the three images. Avoid a whole-flash erase if you need to preserve NVS settings and calibration. [Images, flash settings and SHA-256 checksums](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.19.0/firmware/README.md)

## Restore a board backup

Use the full backup from **that same board**. Restoring it replaces the contents of flash with the saved image, including the settings stored at backup time. Enter manual download mode first, then follow the command-line guide with the current port and backup filename. Check the write verification before restarting. The microSD contents are managed separately. [Command-line installation and recovery](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.19.0/docs/scanner.md#installation-and-recovery)

If a serial port disappears immediately after a reset, reconnect and check the display. Confirm the verification result for each image before declaring the install successful. [Troubleshooting](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Troubleshooting)
