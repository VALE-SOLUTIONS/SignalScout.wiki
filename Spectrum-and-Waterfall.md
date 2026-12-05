![Illustrative spectrum peak and waterfall history, with newer rows at the top](https://raw.githubusercontent.com/wiki/VALE-SOLUTIONS/SignalScout/images/guides/read-the-graphs.svg)

Diagram with illustrative data. Frequency runs horizontally; waterfall history runs downward. A peak alone does not identify a transmitter.

## Graph in Video Link Scanner

Tap the graph above the picture to switch between **Sweep** and **Waterfall**. The receiver keeps its current tune and video view. The sweep trace shows the last completed band pass. The waterfall adds a newest row at the top for each completed pass.

The graph covers **5.362–5.945 GHz**, with **5.8 GHz** at the center and an amber marker at the tuned frequency. Each half has its own frequency scale. If a held analog picture needs to recover, the receiver can pause spectrum retunes to give video capture priority.

![Waterfall above analog video](https://raw.githubusercontent.com/VALE-SOLUTIONS/SignalScout/v1.19.0/docs/img/scout-waterfall.png)

## Dedicated Spectrum screen

From the main menu, open **Spectrum** to see the trace and waterfall together. The screen shows a peak frequency for the visible band.

| Control | Effect |
| --- | --- |
| **5.8 GHz** | Shows the FPV band. |
| **2.4 GHz** | Sweeps 2.400–2.490 GHz. |
| **Hold** | Freezes the current display for inspection. |
| **Resume** | Continues the live sweep. |
| **Back** | Returns to the menu. Select Video Link Scanner to resume video scanning. |

Changing the band clears the waterfall history. Compare readings in the same mode and setup, since levels are relative. A peak indicates observed RF energy. Use the receiver mode and the relevant sync or timing evidence to interpret it.

![Spectrum trace and waterfall](https://raw.githubusercontent.com/VALE-SOLUTIONS/SignalScout/v1.19.0/docs/img/scout-spectrum.png)
