## View recent broadcasts

1. From Video Link Scanner, tap **Back**.
2. Open **RemoteID Check**.
3. Leave the page open to allow the radio to alternate between Wi-Fi and Bluetooth listening. For a bench check, use your own device in its normal broadcasting mode.

The screen listens for OpenDroneID messages carried by **Wi-Fi Beacon**, **Wi-Fi NAN** and **Bluetooth LE** legacy or extended advertisements. Wi-Fi scanning visits 2.4 GHz and supported non-DFS 5 GHz channels. One radio shares its time between the listening modes.

Up to four recent reports show the broadcast ID when available, transport, received signal strength and age. Reports expire after 30 seconds. Broadcast IDs are self-reported. The visible list represents the messages received during the scan windows. Tap **Back** to release the radio for the other modes.

![NM-CYD-C5 RemoteID Check screen with a simulated Bluetooth report](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-all-remote-result.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement.

## Review or save activity

The [Signal Log](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Signal-Log-and-CSV) records Remote ID activity grouped by transport. The on-screen RemoteID Check report list is where you read a received broadcast ID. The CSV export contains the log fields.

A Bluetooth broadcaster was observed on the bench, and the CYD returned to analog reception after leaving this page. Host parser tests cover Beacon, NAN and Bluetooth message formats. [Validation and Limitations](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Validation-and-Limitations)
