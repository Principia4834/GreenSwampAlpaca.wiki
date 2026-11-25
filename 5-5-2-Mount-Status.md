### 5.2 Mount Status

**2026-11-25 17:00**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/mount-status` or `/mount-status/{deviceNumber}`

Displays real-time telemetry for all registered telescope devices. If more than one device is registered, each appears as a separate **tab**. Clicking a tab navigates to `/mount-status/{deviceNumber}` so the view is bookmarkable and deep-linkable.

The page groups pointing coordinates, axis positions, status and mount information. Status includes connection count, slewing, guiding, tracking, limits, park and home. Mount details can include model, firmware, supported capabilities and, for SkyWatcher, controller voltage when available.

![Mount Status page with live telescope telemetry](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/mount-status.png)

| Panel or value | How to read it |
|---|---|
| **Pointing Coordinates** | RA and Dec locate the target on the celestial sphere; altitude and azimuth describe its direction relative to the local horizon. Local hour angle (LHA) indicates its position relative to the local meridian. Pier side reports the mount's orientation. |
| **Axis Positions** | Actual and application X/Y positions are shown in degrees, with the corresponding axis step counts. These are mount-axis values, not interchangeable with sky coordinates. |
| **Status** | Mount Connected and Active Clients describe the connection; Slewing, Pulse Guiding and Tracking describe activity. Limits On and Limit Warning are separate: an enabled limit is not itself a warning, and a warning does not guarantee that motion will stop. At Park and At Home report the mount state. |
| **Mount information** | Mount type, alignment mode, model, firmware and supported features help identify the connected equipment. A home sensor, PPEC or polar LED is not available on every mount. SkyWatcher voltage and power-event fields appear when applicable; a dash means a voltage reading is unavailable. |

Use **Export** to collect settings and logs for diagnosis; inspect the archive for sensitive information before sharing. The page subscribes to live state updates and refreshes automatically; you do not need to reload the browser.

---

[← Previous: 5.1 Home](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-1-Home) | [Next: 5.3 Mount Configuration →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-3-Mount-Configuration)
