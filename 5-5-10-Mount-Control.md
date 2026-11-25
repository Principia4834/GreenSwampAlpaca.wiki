### 5.10 Mount Control

**2026-11-25 17:00**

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

#### Coordinates and Go To

The header displays RA, Dec, azimuth, altitude, local hour angle (LHA) and local sidereal time (LST). LST is the RA currently crossing the local meridian; LHA describes a pointing's position relative to that meridian. Accurate location, time and a correctly established mount position matter when interpreting these values.

Select **RA/Dec** or **Alt/Az** below the target fields. RA accepts hours, minutes and seconds or decimal hours, for example `23 15 12.55` or `23.75`. Dec accepts signed degrees, minutes and seconds or decimal degrees, for example `+56 19 25.57` or `-56.32`. Altitude and azimuth also accept degrees/minutes/seconds or decimal degrees. Check field validation, sign and units before selecting **Go To**. **Copy** puts the current coordinates into the fields; it does not move the mount. **Sync** associates the entered RA/Dec with the current pointing rather than slewing to it; it is available only in RA/Dec mode when the device supports it. A bad sync can make subsequent pointing unreliable.

#### Mount actions and park positions

| Action | Purpose and precautions |
|---|---|
| **Park / Unpark** | Park moves to the selected named park position; unpark releases the parked state. Tracking after unparking is a device setting. Ensure the entire route to the selected park position is clear. |
| **Home** | Move to the mount's configured home reference. Home and a named park position are distinct concepts, even if they happen to have the same coordinates. |
| **Tracking** | Turn tracking on or off. The selected rate is configured under **Tracking & Guiding**. |
| **Flip** | For a GEM, request the opposite side-of-pier orientation. Check clearance and cable travel before proceeding. |
| **Re-sync** | Choose Home or a named park position as the mount's assumed reference. Put the physical mount at that exact reference first; re-sync is not a substitute for moving it there. |
| **AutoHome** | Search for home sensors. Set the maximum search travel; for a GEM the dialog also offers a Dec offset and sensor-position adjustments. The dialog shows progress and offers Stop during the search. Not all mounts have sensors. Observe the actual motion, especially after power loss. |
| **Limits** | Toggle the configured limits. Check their thresholds and actions; warning-only is not an automatic stop. |
| **Settings** | Open the Go To settings panel to select/manage park positions and edit the available tracking and horizon limit controls. Save changes in the panel. |

To create a named park position, connect the mount, carefully place it at the desired safe position and open **Settings → Park Positions → Manage**. Select **Add New**, enter a name of up to 12 characters and create it. **Update** replaces a selected position with the current mount position; **Delete** removes a position, but the last one cannot be deleted. Select the intended park position in the Go To settings panel and save it before parking. Check the position and the travel path on the real mount.

#### Hand Controller

The arrows operate the selected device; the speed slider has eight steps. **Axes** uses axis motion, **Guiding** uses guiding directions, and **Pulse** uses the configurable pulse settings. Diagonal buttons combine directions. Start at a low speed and check the actual movement before relying on direction labels. The centre **Stop** button stops motion.

**One Click Start** switches to click-to-start and click-to-stop operation; when it is off, use the normal press-and-release control. **Direction Keys Off** disables the direction controls while slewing. The gear opens axis options for reversing RA/Az or Dec/Alt and enabling anti-backlash, plus a Pulse tab with duration, interval and rate for each speed step. Save edits in the Pulse tab. Backlash compensation addresses mechanical play; coordinate its use with the guiding application rather than applying multiple compensations blindly.

#### Mount Info dials

**RA/Dec** shows celestial-coordinate dials, **Alt/Az** shows horizon-coordinate dials, and **Optics** shows the actual X/Y axis positions. The three launch buttons open the Axis Chart, Pulse Chart and 3D View for this device; each requires the UI connection.

> **Safety:** A flip, home, park or AutoHome operation can move the mount. Check the route and cables and supervise the movement. Re-sync changes the server's assumed position; ensure the physical mount is actually at the selected reference position first. Test configured limits on your equipment and do not assume that a warning alone stops motion.

Some astronomical and operational concepts in this guide are informed by the legacy [GS Server manual](https://greenswamp.org/manual/main-window). That manual describes the separate desktop application; its controls and procedures should not be assumed to exist in Alpaca Server.

---

[← Previous: 5.9 Pulse Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-9-Pulse-Chart) | [Next: 5.11 3D Telescope View →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-11-3D-Telescope-View)
