## Read the log

Tap **Back**, then **Signal Log** below the scanner cards on the main menu. Entries appear newest first. Use **Older** and **Newer** to page through them. The log collects detections from Video Link Scanner, Control Link Scanner and RemoteID Check when those modes see activity.

Tap an entry to see the signal type, frequency and band where available, last measured strength, and first-seen, last-seen and most recent observed loss times. Remote ID entries are grouped by transport. Times are recorded as a boot number and seconds since that boot, so use both columns when comparing sightings across restarts.

![Signal Log](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-signal-log.png)

The active log survives restarts and holds 32 entries. When it fills, existing entries can still update. Save or clear the log to make room for new entries. New entries and observed losses are saved promptly. Repeat sightings are checkpointed periodically and when opening the log. An abrupt power loss can leave an older last-seen time.

![Signal Details screen showing an analog entry frequency, strength, first seen, last seen and last loss](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-signal-details.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement.

## Save to microSD

1. Insert a writable card.
2. Open **Signal Log** and choose **Save to SD**.
3. Find the numbered file at the root of the card, for example `SC000001.CSV`. Later exports use an available number.
4. After Scout writes and verifies the archive, it clears the active log. If the export fails, your entries remain available for retry.

| CSV fields | What they describe |
| --- | --- |
| Signal, Band, MHz | Detected class, band and estimated or tuned frequency when available. |
| Strength, Unit | Last measured level in the mode's own units. Compare readings within the same mode. |
| First boot, First seconds | First recorded observation. |
| Last boot, Last seconds | Latest retained observation. |
| Lost boot, Lost seconds | Most recent observed loss. Blank means a loss time was unavailable. |

**Clear** empties the active log after confirmation. Existing CSV archives stay on the card. Review exports before sharing them. Full flash backups can contain the active log and other device data. [Installation and Recovery](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Installation-and-Recovery)
