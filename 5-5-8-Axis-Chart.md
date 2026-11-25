### 5.8 Axis Chart

**2026-11-25 17:09**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/charts/radec/{deviceNumber}`

In **Control**, connect the selected telescope and select **Axis Chart** in **Mount Info**. The chart opens in a separate window and plots the two mount axes over time. The labels reflect the mount's alignment mode.

![Axis Chart with axis traces and chart controls](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/axis-chart.png)

| Control | Purpose |
|---|---|
| **Data window** | Select the recent time span, from 10 seconds to 30 minutes. |
| **Scale** | Display values in steps, degrees or arc-seconds. |
| **Pause / Resume** | Freeze the current display for inspection, then return to the rolling live view. |
| **Axis switches** | Show or hide either axis series. |
| **Clear** | Clear the displayed chart data. |

#### Axis Chart control details

- **Title and axes:** the title identifies the device and plotted axes. The horizontal axis is time; the vertical axis uses the selected scale. The axis names follow the alignment mode, for example RA/Dec or Az/Alt. The switches hide or show individual lines; they do not stop the mount.
- **Data window:** choose **10 seconds, 30 seconds, 2 minutes, 5 minutes, 15 minutes or 30 minutes** of recent data. It is unavailable while paused.
- **Scale:** choose **Steps**, **Degrees** or **Arc-seconds**. Changing scale changes the presentation of position data, not the mount's tracking speed.
- **Pause / Resume:** Pause takes a snapshot of the visible window. The paused chart exposes download, zoom, pan and reset controls; Resume returns to the rolling live view. A paused snapshot is not a permanent recording.
- **Clear:** clears the chart's collected points and paused snapshot. If paused, the Axis Chart returns to live mode. New samples can appear afterwards.
- **Connection indicator:** Reconnecting or Disconnected describes the chart's connection to the server, not a physical limit or safety status. Allow browser pop-ups if the window does not open. The chart has no point-hover tooltip enabled.

---

[← Previous: 5.7 Check Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-7-Check-Settings) | [Next: 5.9 Pulse Chart →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-9-Pulse-Chart)
