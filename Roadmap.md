Planned work for SignalScout. Nothing here is implemented yet. Boards: [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants).

| To do | Boards | Notes |
| --- | --- | --- |
| Sleep / low-energy mode | All | Dim or blank the screen and pause scanning after a period without input; wake on touch, BOOT or the encoder. Most useful on the battery boards (S3 1.69, AMOLED 2.06 watch). |
| Power the C5 from inside the watch case | AMOLED 2.06 + XIAO ESP32-C5, C5 Mini | The wired link works, but a XIAO fed from the watch's VCC3V3 pad did not start, with or without the watch battery. Measure that pad, or fit the C5 its own small LiPo. |
| Brightness control | All | A Settings control, saved across restarts. PWM backlight on the NM-CYD-C5 (GPIO25), the C5 LCD 1.47 (GPIO10) and the S3 1.69; panel brightness command on the AMOLED 2.06. |
| Volume control | NM-CYD-C5, S3 1.69, AMOLED 2.06 | A Settings control for clicks and, on the 2.06, voice warnings (ES8311 codec volume). Not applicable to the C5 LCD 1.47, which has no buzzer. |
| Model comparison table | Wiki | A full feature-by-feature table of every variant: bands, video preview, waterfall, touch, LED, sound, voice, SD, battery, composite out, flip, install method and status. The [Board Variants](https://github.com/VALE-SOLUTIONS/SignalScout/wiki/Board-Variants) summary table is the starting point. |
