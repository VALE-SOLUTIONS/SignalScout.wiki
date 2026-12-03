## Preview patterns

From the main menu, open **Composite Bench**. It starts with a black NTSC test picture. **Next pattern** cycles black, bars, grid, ramp, split black and white, and a moving box. Choose **Use PAL** or **Use NTSC** to change timing. The CYD shows the same quantized pattern used for the optional wired output in either orientation.

![Composite Bench screen](https://raw.githubusercontent.com/VALE-SOLUTIONS/SignalScout/v1.19.0/docs/img/scout-composite-bench.png)

**Back** stops the output and releases the pattern buffer. Video scanning pauses while Composite Bench is open.

## Wired bench output

The optional output is for a wired composite monitor or capture input. Follow the RockBase P5 diagram and use the external resistors documented for the board revision. The voltage figures are calculated for one 75 Ω input. The PAL and NTSC patterns are monochrome and progressive. External monitor lock and voltage still need physical verification.

**Disconnect the composite harness from P5 before returning to receiver use.** A connected monitor loads GPIO4 and GPIO5, which the USB PARLIO capture path and diagnostics share.

The guide documents the GPIO connections, level calculations and USB pattern commands. [Wiring and bench reference](https://github.com/VALE-SOLUTIONS/SignalScout/blob/v1.19.0/docs/composite-bench.md)
