## Install from the browser

The current universal installer is **v1.21.0**. Its version is separate from the
firmware version shown for each board. The [release page](https://github.com/VALE-SOLUTIONS/SignalScout/releases/tag/v1.21.0)
provides the offline HTML, board manifest and download checksums. The online
installer is built from that published tag. The older v1.19.0 download is the
original CYD-only installer.

The release workflow runs the four-board browser suite and checks deployment
permission before publishing. After deployment, it verifies the live downloads
and every firmware image against the checked release. The display builds use the stable personal-build baseline (user-reported).
Exact hardware confirmations remain separate; changed packages are not
automatically labeled Testing pending.

1. Check the exact C5 model printed on your board. Both installers offer NM-CYD-C5, Waveshare C5 Touch LCD 1.69, Waveshare C5 LCD 1.47 and Headless C5 Mini. All three display-board packages are 1.21.0 Stable (user-reported); headless is 1.21.0-headless Experimental.
2. Choose an installer in desktop Chrome or Edge: open the [online installer](https://vale-solutions.github.io/SignalScout/) to load the firmware over the internet, or [download the offline installer](https://vale-solutions.github.io/SignalScout/SignalScout-Offline-Flasher.html) and open the saved file. The online installer verifies the hosted firmware before enabling installation; the offline file bundles firmware and flashing tools.
3. Choose your exact **Board model** in the installer. Close serial monitors and other flashers, then connect USB with a data cable. The selected package is checked before connection is enabled.
4. Follow the connection instructions for the selected board. For LCD 1.47 and Headless C5 Mini, hold BOOT, tap RESET and release BOOT before connecting. Click **Connect board** and select its serial port. The installer checks ESP32-C5, the selected 4 or 16 MB flash size, and security state. Board selection stays locked while connected.
5. Choose **Save 4 MB backup** or **Save 16 MB backup**, as shown for your board, to keep a verified copy of the current flash. Store it privately. The backup can contain settings and other private data. The microSD card and eFuses are outside the flash backup.
6. Choose **Install SignalScout**. Leave the board connected through write and verification.
7. Press **RESET** after the page reports success. Complete touch calibration if prompted. The selected board starts its own firmware; screens and controls depend on the board.

![Online installer showing the NM-CYD-C5 firmware target and the four-board selector](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/online-installer.png)

Actual online-installer page after downloading and checking its firmware. No board is connected in this screenshot.

![Offline installer showing its bundled firmware and the manual connection option](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/screenshots/offline-installer.png)

Actual offline-installer page with NM-CYD-C5 selected. Use the same selector for the other three C5 packages; all are embedded in the downloaded HTML.

## Enter download mode manually

1. Hold **BOOT**.
2. Press and release **RESET**, keep **BOOT** held for about two seconds, then release it.
3. A blank LCD is expected while the chip is in download mode. Expand **Manual connection** in the installer and choose **Connect in download mode**.
4. If the native port still fails to appear, disconnect all power, reconnect the native USB cable and repeat the sequence.

## Flash layout and updates

The following offsets apply to the three display-board packages. The headless Mini also writes **OTA initialization at `0xF000`** and uses its own two-slot partition table. Both installers choose the complete layout automatically; for manual flashing, use the selected package’s `flasher_args.json`.

| Image | Address |
| --- | --- |
| Bootloader | `0x2000` |
| Partition table | `0x8000` |
| SignalScout factory application | `0x20000` |

Write all three images when installing on stock firmware or migrating from the old dual-app partition map. An app-only update is appropriate for a board with the verified standalone Scout layout. The standard installer writes the sectors for the three images. Avoid a whole-flash erase if you need to preserve NVS settings and calibration. [Images, flash settings and SHA-256 checksums](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.21.0/firmware/README.md)

## Restore a board backup

Use the full backup from **that same board**. Restoring it replaces the contents of flash with the saved image, including the settings stored at backup time. Enter manual download mode first, then follow the command-line guide with the current port and backup filename. Check the write verification before restarting. The microSD contents are managed separately. [Command-line installation and recovery](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.21.0/docs/scanner.md#installation-and-recovery)

If a serial port disappears immediately after a reset, reconnect and check the display. Confirm the verification result for each image before declaring the install successful. [Troubleshooting](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Troubleshooting)

[1.21 screenshot gallery for every board and both flashers](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Screen-Gallery).
