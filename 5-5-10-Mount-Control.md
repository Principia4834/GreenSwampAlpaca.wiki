### 5.10 Mount Control

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/mount-control` or `/mount-control/{deviceNumber}`

Select a telescope tab, then use **Connect** at the lower right to connect the UI client. Connection from another application does not replace this step for enabling the UI controls. Use the disconnect icon when finished. The top readout and indicator row show coordinates, connection count and mount state; hover over an icon for its description.

![Mount Control page with GOTO, hand controller and Mount Info panels](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/mount-control.png)

- **GOTO:** select RA/Dec or Alt/Az, enter the target and use **Go To**. **Copy** fills the target from the current position; **Sync** is available for supported RA/Dec operations. Check the target and mount clearance before moving.
- **Mount actions:** the icon buttons provide park/unpark, home, tracking, GEM pier-side flip, re-sync, AutoHome, limits and settings where available. Availability depends on connection, state and mount capability. The settings panel includes park-position and tracking-limit controls.
- **Hand Controller:** choose Axes, Guiding or Pulse mode, set the speed and use the direction buttons. The centre Stop button stops motion. The settings button opens hand-controller and pulse options.
- **Mount Info:** choose RA/Dec, Alt/Az or Optics dials, or open the Axis Chart, Pulse Chart and 3D View. These buttons require the UI connection.
- **Bottom bar:** use the red Stop button to stop motion, the connection icon to connect/disconnect and the power icon to open the shutdown dialog.

![Mount Info panel showing the chart and 3D view launchers](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/mount-info-launchers.png)

> **Safety:** A flip, home, park or AutoHome operation can move the mount. Check the route and cables and supervise the movement. Re-sync changes the server's assumed position; ensure the physical mount is actually at the selected reference position first. Test configured limits on your equipment and do not assume that a warning alone stops motion.

---

[← Previous: 5.9 Pulse Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-9-Pulse-Chart) | [Next: 5.11 3D Telescope View →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-11-3D-Telescope-View)
