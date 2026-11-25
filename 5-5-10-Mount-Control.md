### 5.10 Mount Control

**2026-11-25 17:47**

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

#### Page header, indicators and bottom bar

The telescope tabs select the device; a **Simulator** badge identifies the simulator. **Export** opens a settings and logs archive dialog showing the estimated file count and size. **Create** starts the download and shows progress; **Cancel** closes before creation, and an error offers **Retry** or **Close**. Review the archive for sensitive information before sharing.

The coordinate header displays RA, Dec, azimuth, altitude, local hour angle (LHA) and local sidereal time (LST). LST is the RA currently crossing the local meridian; LHA describes a pointing's position relative to that meridian. Accurate location, time and a correctly established mount position matter when interpreting these values.

| Indicator | Meaning |
|---|---|
| Home / P | At home / at park, respectively; inactive appearance means the corresponding state is not active. |
| Moving / tracking / pulse | Slewing, tracking including rate, and active pulse guiding. These are status indicators, not buttons. |
| Pier-side arrow | Reported side of pier; its tooltip identifies the side. |
| Limits | Shows off, on, or triggered; hover for the current state. An enabled limit is not proof of safe clearance. |
| Voice / link and count | Voice announcement state and the number of connected clients. The UI has its own connection; another client's connection does not enable its controls. |

The bottom **power** button opens a shutdown confirmation, including a warning when mounts are connected; cancel it to leave the server running. The red **Stop** requests an emergency stop for the selected mount and is enabled after the mount has connected at least once. The **Connect / Disconnect** button controls the UI client; a spinner indicates connection is in progress. Disconnecting the UI is not a substitute for stopping a moving mount or parking it.

#### Coordinates and Go To

Select **RA/Dec** or **Alt/Az** below the target fields. Enter either decimal values or one, two or three coordinate components. Components may be separated by spaces or colons; RA also accepts `h`, `m` and `s` suffixes, while angular coordinates accept degree and prime marks. Examples include `23 15 12.55`, `23:15:12.55`, `23h 15m 12.55s`, `23.75`, `+56° 19′ 25.57″` and `-56.32`. A single comma is accepted as a decimal separator when there is no period in the input; do not use a comma to separate coordinate components. Decimal values are displayed with a period.

RA is in hours and must be at least 0 and less than 24. Dec and altitude are in degrees from −90 to +90; azimuth is from 0 to 360. In component form, minutes must be whole numbers from 0 to 59 and seconds may be decimal but must be at least 0 and less than 60. RA and azimuth cannot be negative; Dec and altitude may have a leading sign. Invalid or out-of-range input is rejected before motion.

**Copy** puts the current coordinates into the fields; it does not move the mount. **Sync** associates the entered RA/Dec with the current pointing rather than slewing to it; it is available only in RA/Dec mode when the device supports it. A bad sync can make subsequent pointing unreliable.

Both **Go To** and **Sync** show a confirmation with the formatted coordinate pair: inspect it and choose **Accept** or **Cancel**. Go To checks the target against the configured horizon Go To limit before confirmation; a rejected target does not initiate a slew. Accepting a valid Go To requests motion; accepting Sync changes the assumed pointing. Watch for warning or error messages.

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

Park, unpark and home each request confirmation. Tracking and the limits toggle act directly without a confirmation dialog.

| Button | Availability |
|---|---|
| **Park / Unpark** | Requires the UI connection and the corresponding mount capability (**Can Park** or **Can Unpark**). |
| **Home** | Requires the UI connection, a home-capable mount and a mount that is not parked. |
| **Tracking** | Requires the UI connection. |
| **Flip** | Shown only in GEM mode; requires the UI connection and is disabled while slewing. |
| **Re-sync** | Requires the UI connection and is disabled while slewing. |
| **AutoHome** | Requires the UI connection and is disabled while parked. The button does not establish that the hardware has home sensors; confirm support before starting. |
| **Limits** | Requires the UI connection. |
| **Go To settings cog** | The panel is within the UI-connection-disabled Go To controls. |

**Flip Side of Pier dialog:** **Flip Now** requests the opposite pier side while retaining the sky position, subject to the flip limits. **Flip on next GoTo** changes the deferred-flip setting. The dialog's **Cancel** closes without an immediate flip, but still applies the current switch value; restore the switch first if you do not want to change it. Check physical clearance for either operation.

**Re-sync dialog:** select **Home** or **Park**; for Park, choose a named position. **Re-sync** applies the selected reference, and **Cancel** closes the dialog. Park is unavailable if no named positions exist. This changes the assumed reference, not the physical location.

**AutoHome dialog:** **Degree limit** is the maximum search travel (20–179°, initially 100°). In GEM mode, **Dec offset** offers 0, −90 or +90° after finding home; the RA and Dec sensor-position fields accept 85–95° in 0.1° steps. **Reset sensor positions to 90** changes both entries to 90°. **Start** begins the search, the progress bar shows progress, and **Stop** requests a stop while it is running; **Cancel** closes before starting. Confirm sensor support on Status, watch the mount and verify the resulting reference before further slews.

#### Go To settings cog and nested controls

Open the cog in the Go To panel. Expand each section to reveal its controls:

| Section or control | Meaning |
|---|---|
| **Park Positions** | The dropdown selects the intended active park position. The adjacent cog opens the park manager; selection is disabled if the UI is disconnected or parking is unsupported. |
| **Tracking Limits** | Select **No action**, **Stop tracking** or **Park**. Its cog reveals **Flip Angle** (0–30°) and **Tracking Limit After Flip Angle** (0–15°). These are angular settings, not time values. |
| **Horizon Limits** | Select **No action**, **Stop tracking** or **Park**. Its cog reveals **Horizon Tracking Limit** and **Horizon Go To Limit**; the latter accepts −20 to 30°. The Go To limit is distinct from the tracking action. |
| **Voice announcements** | Enable or disable voice announcements for the connected device. |
| **Save / Cancel / Close** | Save applies pending edits to the running mount settings; this panel does not write the device settings file. To retain settings across a restart, make and save the corresponding changes in Settings Explorer. Cancel discards pending panel edits; with no pending edits, Close exits. Park-manager actions below apply immediately and are not staged by this panel. |

In the **park manager**, select a position; **Update** replaces it with the current mount position and **Delete** removes it immediately without a confirmation dialog. At least one position must remain, so Delete is disabled when only one exists. **Add New** reveals a name field (up to 12 characters), **Create**, and **Cancel**. Creating or updating requires a running mount; **Close** closes the manager. To create a safe position, connect the mount, carefully move it to the desired position, then create the name. Select the intended position in the Go To panel and save it. Check the entire route before parking. When a limit action is set to Park, verify the corresponding park destination in **Settings Explorer → Limits** too.

#### Hand Controller

The arrows operate the selected device; the speed slider has eight steps. **Axes** uses axis motion, **Guiding** uses guiding directions, and **Pulse** uses the configurable pulse settings. Diagonal buttons combine directions. Start at a low speed and check the actual movement before relying on direction labels. The centre **Stop** button stops motion.

**One Click Start** switches to click-to-start and click-to-stop operation; when it is off, use the normal press-and-release control. Clicking a different direction in one-click mode stops the previous direction before starting the new one. **Keys Off for Go To** requests that direction keys be disabled while slewing. The speed, mode and these checkboxes are saved as they change.

The hand-controller cog opens **HC Settings** for the selected device:

| Tab / field | Meaning |
|---|---|
| **Axis Settings → Flip RA/Az** | Reverse the RA/azimuth direction. |
| **Axis Settings → Flip Dec/Alt** | Reverse the Dec/altitude direction. |
| **Axis Settings → Anti-backlash RA/Az, Dec/Alt** | Enable compensation separately for each axis. These four checkboxes apply and save immediately; closing or cancelling the Pulse tab does not undo them. |
| **Pulse Guide Rates → Speed** | Identifies one of the eight speed-slider steps. |
| **Duration (ms)** | Pulse duration for that speed, minimum 1 ms. |
| **Interval (ms)** | Interval for that speed, minimum 1 ms. |
| **Rate** | Motion rate for that speed, from 0.001 up to the displayed maximum slew rate. |
| **Save / Cancel** | On the Pulse tab, Save applies the edited pulse table; Cancel closes without saving its pending table edits. |

Backlash compensation addresses mechanical play; coordinate its use with the guiding application rather than applying multiple compensations blindly.

#### Mount Info dials

Choose **RA/Dec** for the right-ascension and declination dials, **Alt/Az** for azimuth and altitude, or **Optics** for the actual X/Y axis positions. The three launch buttons open the Axis Chart, Pulse Chart and 3D View for this device; all three are disabled until the UI client is connected.

The legacy [GS Server manual's Main Window reference](https://greenswamp.org/manual/main-window) remains useful for interpreting coordinate readouts such as LHA/LST and for the distinction between axis motion and guiding directions. It describes the older desktop program: controls such as mouse lock, scheduled parking and spiral search are not features of this web page.

> **Safety:** A flip, home, park or AutoHome operation can move the mount. Check the route and cables and supervise the movement. Re-sync changes the server's assumed position; ensure the physical mount is actually at the selected reference position first. Test configured limits on your equipment and do not assume that a warning alone stops motion.

Some astronomical and operational concepts in this guide are informed by the legacy [GS Server manual](https://greenswamp.org/manual/main-window). That manual describes the separate desktop application; its controls and procedures should not be assumed to exist in Alpaca Server.

---

[← Previous: 5.9 Pulse Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-9-Pulse-Chart) | [Next: 5.11 3D Telescope View →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-11-3D-Telescope-View)
