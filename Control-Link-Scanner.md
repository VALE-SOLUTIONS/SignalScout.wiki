Open **Control Link Scanner** from the main menu. It shows a live 2400–2490 MHz waterfall between the **ELRS LoRa** and **DJI OcuSync** cards.

| Card | Evidence |
| --- | --- |
| **ELRS LoRa** | Repeated matching LoRa timing across multiple hop frequencies. Coverage is limited to 812.5 kHz LoRa modes with spreading factors 5 through 8. |
| **DJI OcuSync** | Repeated timing matches near an estimated frequency. The waveform can come from either end of the link. |

![Actual 1.21 Control Link Scanner UI with demo readings](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/1.21.0/nm-cyd-c5/scout-control.png)

Actual 1.21.0 firmware UI rendered from its C drawing code with demo signals; not a live RF measurement.

## Read the cards

- **Prob** estimates whether the timing match will repeat across sweeps. Treat it as evidence of repeatability.
- **RSSI** shows sample power relative to ADC full scale (dBFS). Gain affects the reading.
- **LQ** shows the waveform correlation of the most recent accepted capture. It measures how well the samples matched the timing check.

This screen focuses on supported 2.4 GHz waveforms. ELRS FLRC, sub-GHz ELRS and Crossfire are outside its coverage. Use your own transmitter for a bench check. A RadioMaster T8L produced a **Likely ELRS** result on the CYD. The DJI check has synthetic timing coverage and still needs a live linked-controller test.

Tap **Back** to stop this sweep. Select **Video Link Scanner** to resume analog and digital video monitoring. [Control link coverage](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.21.0/docs/scanner.md#control-link-scanner)
