### 5.2 Mount Status

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/mount-status` or `/mount-status/{deviceNumber}`

Displays real-time telemetry for all registered telescope devices. If more than one device is registered, each appears as a separate **tab**. Clicking a tab navigates to `/mount-status/{deviceNumber}` so the view is bookmarkable and deep-linkable.

The page groups pointing coordinates, axis positions, status and mount information. Status includes connection count, slewing, guiding, tracking, limits, park and home. Mount details can include model, firmware, supported capabilities and, for SkyWatcher, controller voltage when available.

![Mount Status page with live telescope telemetry](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/mount-status.png)

The page subscribes to live state updates and refreshes automatically; you do not need to reload the browser.

---

[← Previous: 5.1 Home](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-1-Home) | [Next: 5.3 Mount Configuration →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-3-Mount-Configuration)
