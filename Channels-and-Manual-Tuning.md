## Tune a known frequency

1. Open **Video Link Scanner** and tap **Manual**. This holds the current channel.
2. Use the arrows next to **Channel** to move through presets, or tap **Channel** to open the tuner.
3. Choose **Band / Ch** to select a band and channel number. Choose **Frequency** to enter a whole number from **5362** to **5945 MHz**.
4. Tap **Tune** to apply the selection. **Back** returns to the scanner with the previous frequency.
5. When already on a custom frequency, the arrows find the closest preset above or below it. **Auto scan** starts a fresh automatic sweep.

![Band and channel picker](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-tune-channel.png)

![Actual 1.21.0 manual frequency entry screen](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-tune-frequency.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement.

## Preset frequencies in MHz

| Band | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 5865 | 5845 | 5825 | 5805 | 5785 | 5765 | 5745 | 5725 |
| B | 5733 | 5752 | 5771 | 5790 | 5809 | 5828 | 5847 | 5866 |
| E | 5705 | 5685 | 5665 | 5645 | 5885 | 5905 | 5925 | 5945 |
| F | 5740 | 5760 | 5780 | 5800 | 5820 | 5840 | 5860 | 5880 |
| R | 5658 | 5695 | 5732 | 5769 | 5806 | 5843 | 5880 | 5917 |
| L | 5362 | 5399 | 5436 | 5473 | 5510 | 5547 | 5584 | 5621 |

**F8 and R7** share 5880 MHz. Nearby presets can also decode the same analog signal. The Auto sweep checks the listed centers. Enter the exact frequency shown by your bench source when comparing picture quality.

[Video Link Scanner](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Video-Link-Scanner) · [Preset table in source](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.21.0/espsoup/main/families/c5_c6_c61/cyd_ui.h#L22-L29)
