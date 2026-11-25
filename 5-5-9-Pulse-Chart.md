### 5.9 Pulse Chart

**2026-11-25 17:00**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/charts/pulse/{deviceNumber}`

Open **Pulse Chart** from the connected telescope's **Mount Info** panel. It displays accepted and rejected RA and Dec guide pulses sent to the mount. Rejected pulses were not processed; investigate repeated rejections using the mount and guiding software settings rather than changing thresholds blindly. An empty plot can simply mean no guiding pulses have been received.

![Pulse Chart with pulse series and chart controls](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/pulse-chart.png)

| Control | Purpose |
|---|---|
| **Data window** | Choose the recent time span. |
| **Units** | Select milliseconds, arc-seconds or steps. |
| **Chart type** | Show accepted pulses as bars, points or lines; rejected pulses are points. |
| **RA / RA rejected / Dec / Dec rejected** | Show or hide the corresponding series. |
| **Pause / Resume** | Inspect a frozen snapshot or return to live display. |
| **Clear** | Clear the displayed pulse data. |

A guide pulse is a timed correction requested by a guiding client; it is not itself a measurement of the star's tracking error. Use the RA and Dec switches to isolate one axis, and compare the rejected series with the guiding client's own logs. The minimum pulse settings are per axis in **Tracking & Guiding**; check those and the client configuration before adjusting them. Chart units and appearance change the presentation, not the guiding commands.

Both charts save their display selections. The charts are diagnostic views; do not infer mount safety from them.

---

[← Previous: 5.8 Axis Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-8-Axis-Chart) | [Next: 5.10 Mount Control →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-10-Mount-Control)
