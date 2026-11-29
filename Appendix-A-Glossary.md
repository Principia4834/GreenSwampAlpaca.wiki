[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [← 10. Troubleshooting](https://github.com/Principia4834/GreenSwampAlpaca/wiki/10.-Troubleshooting) · [Appendix B — File and Directory Locations →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Appendix-B-File-and-Directory-Locations)

## Appendix A — Glossary

This glossary explains the astronomy and telescope terms used in this guide. More terms will be added as the guide grows.

### A.1 Terms

**Active clients** — The ASCOM programs currently connected to a device. Shown on the Mount Status page.

**Actual and App axis position** — Two views of where each mount axis is. *Actual* is the angle the axis has physically turned to, read from the mount. *App* is the same angle converted into the server's working coordinate system, allowing for mount type, hemisphere and pier side. Sky coordinates are calculated from the App values.

**Alignment mode** — The type of mount geometry a device uses: German equatorial (`GermanPolar`), polar or fork equatorial (`Polar`) or alt-azimuth (`AltAz`). See [A.2 Mount types](#a2-mount-types).

**Alpaca** — See *ASCOM Alpaca*.

**Altitude (Alt)** — How high an object is above the horizon, in degrees. The horizon is 0° and the point directly overhead (the zenith) is 90°.

**Anti-backlash** — See *Backlash*.

**ASCOM** — Astronomy Common Object Model: the industry standard that lets astronomy software and equipment such as mounts, cameras and domes work together.

**ASCOM Alpaca** — The network version of ASCOM. Software and equipment talk to each other using ordinary web (HTTP) connections, so they can be on different computers and different operating systems. The server also supports Alpaca discovery, which lets client software find it on the network automatically.

**AutoHome** — A search in which the mount moves each axis in small steps until it finds its home sensor. It recovers a known position after, for example, a power loss. Only mounts with home sensors can use it.

**Azimuth (Az)** — The compass direction of an object along the horizon, in degrees: north is 0°, east is 90°, south is 180° and west is 270°.

**Backlash** — The small amount of free play in a mount's gears. When an axis reverses direction, the motor turns a little before the telescope starts to move. Backlash compensation adds a few motor steps to take up that slack. Guiding software may also compensate, so avoid stacking both without care.

**Baud rate** — The speed of a serial connection, in bits per second. The server and the mount must use the same baud rate.

**Capabilities** — A code the SkyWatcher controller reports to say which features it supports. It is shown as received and is mainly useful when asking for support.

**Celestial pole** — The point in the sky around which the stars appear to turn. An equatorial mount's right ascension axis is aligned with it.

**Client** — Any program that connects to the server to control a mount, such as a planetarium, imaging or automation application. Several clients can connect to the same device at once.

**Custom gearing** — Lets you enter new gear details if you have replaced gears or changed the ratio. Enter the total steps for RA and Dec, and the total worm steps for each axis; the total steps divided by the total worm steps gives the number of teeth on the worm wheel. Use whole numbers only, and round down if the result has a fraction. Leave it off unless you have changed the gearing. See *Steps per revolution*, *Worm steps per revolution* and *Tracking offset*.

**Declination (Dec)** — How far an object is north or south of the celestial equator, in degrees. It is the sky's equivalent of latitude: +90° at the north celestial pole and −90° at the south.

**Device number** — The whole number (0, 1, 2, …) that identifies each telescope on the server. Clients use it to choose which mount to control.

**Encoders** — Position sensors on the mount axes. When fitted, the mount can report where it is actually pointing rather than where it was told to go.

**Frequency (timer frequency)** — The speed of the clock in the motor controller that times the motor steps. It is reported by the controller for each axis and you do not set it.

**Guide pulse (pulse guiding)** — A very short movement command sent by guiding software to correct small tracking errors. It is measured in milliseconds and sent to the right ascension or declination axis.

**Hand controller** — The on-screen direction buttons (and optional gamepad) used to move the mount by hand.

**Home** — A known reference position of the mount, used as a starting point when the mount is not sure where it is pointing. On a German equatorial mount it is counterweight down with the declination axis pointing at the celestial pole. On a polar mount it is azimuth pointing south (north in the southern hemisphere) with the tube 5° above horizontal. On an alt-az mount it is azimuth pointing north with the tube horizontal. Home is not the same as a park position, even if the coordinates match.

**Home sensor** — A switch or sensor on the mount that lets it find its home position by itself, used by AutoHome. Not every mount has one.

**Horizon limit** — The lowest altitude the mount is allowed to track or Go To. The server can stop tracking, park, or do nothing when it is reached.

**Hour angle (LHA)** — How far an object is east or west of the local meridian, measured as a time or angle. The local hour angle (LHA) is shown on the status pages.

**Limit warning** — An indication that an axis is at, or close to, one of its limits. It is a prompt to act; it does not by itself stop the mount.

**Local sidereal time (LST)** — The right ascension that is crossing the local meridian right now. It is the sky's clock for your location.

**Meridian** — The imaginary line in the sky running from north to south through the point directly overhead. Objects are highest in the sky when they cross it.

**Meridian flip** — On a German equatorial mount, swinging the telescope from one side of the pier to the other as an object crosses the meridian. This keeps the counterweight below the telescope and avoids collisions with the pier.

**Minimum pulse** — The shortest guiding pulse, in milliseconds, that the mount will carry out for each axis. Shorter pulses are rejected because they are too small to move the mount reliably.

**One Click Start** — A hand controller option: click a direction once to start moving and click again to stop, instead of holding the button.

**Park** — A chosen position in which the mount is stopped and stored safely. A mount can have several named park positions.

**PEC / PPEC** — Periodic error correction. A mount's gearing has small repeating errors. PEC (or PPEC, its programmable form) records and corrects them on mounts that support it. Check the mount's own documentation before changing these settings.

**Pier side** — Which side of the pier a German equatorial mount's telescope is on (east or west). A meridian flip changes it.

**Power event** — A report from the SkyWatcher controller that its supply voltage dropped too low. Shown on the Mount Status page.

**Refraction** — The bending of light as it passes through the atmosphere, which makes objects look slightly higher than they are. When refraction correction is on, the server adjusts coordinates to allow for it, using the temperature and elevation you have set.

**ReSync** — Telling the mount that it is at Home or at a named park position, without moving it. Unlike *Sync*, it uses a reference position rather than sky coordinates.

**Right ascension (RA)** — How far east an object is along the celestial equator from a fixed reference point, measured in hours (0–24). It is the sky's equivalent of longitude. RA and Dec together locate an object on the sky.

**Sidereal rate** — The speed at which the stars appear to move across the sky, one turn in about 23 hours 56 minutes. A mount tracks at this rate to keep a star fixed in the telescope's view.

**Slew** — A fast movement of the mount to a new position, for example when you use Go To.

**Steps per arc-second** — How many motor steps move an axis by one arc-second of sky. It is the steps per revolution divided by 360 and then by 3,600, and is shown for RA and Dec on the Mount Status page. A larger number means finer movement.

**Steps per revolution** — The number of motor steps needed to turn an axis once through 360°. It depends on the motor, gearbox and gears, and is reported by the controller for each axis (RA and Dec). The charts use it to convert steps into degrees and arc-seconds. See *Worm steps per revolution*.

**Sync** — Telling the mount that it is currently pointing at a given position so that it corrects its idea of where it is.

**Tracking** — Moving the mount continuously to follow an object as the sky turns.

**Tracking limit** — How far past the meridian a mount may keep tracking before the server stops it, parks it or does nothing.

**Tracking offset** — A small percentage of sidereal speed added to the tracking rate to cancel steady drift. Leave it at zero until a drift test shows an offset is needed. It is applied only while tracking is below twice sidereal speed. Shown as Custom OffsetOk  RA / Dec on the Mount Status page.

**Worm steps per revolution** — The number of motor steps for one full turn of the worm gear on an axis. Dividing the axis's steps per revolution by this gives the number of teeth on the worm wheel.

**Zenith** — The point in the sky directly overhead (altitude 90°).

### A.2 Mount types

The server supports three types of mount, called alignment modes. The mount type determines how the server tracks an object in the sky and how it converts coordinates.

| Alignment Mode | Typical Hardware | Notes |
| --- | --- | --- |
| **GermanPolar** (GEM) | German Equatorial mounts (e.g. EQ5, EQ6, AZ-EQ) | RA and Dec axes; meridian flip required; pier-side awareness; hour angle limit |
| **Polar** | Fork or dual-axis equatorial mounts (e.g. modified EQ8) | RA and Dec axes; no meridian flip; polar primary telescope side selectable |
| **AltAz** | Dobsonian, single-arm, computerised alt-az (e.g. AZ-GTi) | Altitude and azimuth axes; horizontal tracking limit; no pier-side concept |

GSS supports three types of mount:

- German Equatorial
- Polar Equatorial
- Altitude Azimuth

Mount Types screenshot
**German Equatorial** – The German equatorial mount, often called a “GEM”, for short, has a T-shape, where the lower bar is the right ascension axis and the upper bar is the declination axis. The right ascension axis is aligned with the celestial pole. Celestial objects are tracked by rotating this axis at the sidereal rate.

The counterweight balances the telescope, reducing flex in the mount and allowing low power motors to be used.

A German equatorial mount has two possible orientations for each point on the celestial sphere. A meridian flip swaps between the two orientations, pier East and pier West, ensuring that the counterweight is below the telescope and preventing collisions with the pier.

Mount Types screenshot
**Polar Equatorial** – The Polar equatorial mount, in a dual telescope or fork configuration can allow arbitrary rotation around both the right ascension and declination axis. The right ascension axis is aligned with the celestial pole. Celestial objects are tracked by rotating this axis at the sidereal rate.

There is no counterweight for a polar equatorial mount. Dual telescopes balance each other, and a canted pier means that collisions are avoided. A single telescope is automatically balanced when mounted centrally in a fork which also allows free movement.

A Polar equatorial mount has two possible orientations for each point on the celestial sphere. Hardware and cable wrap constraints may prevent slewing to both orientations. Hardware limits, in certain cases, may make some celestial coordinates unreachable in either orientation. A polar flip swaps between the two orientations, normal and through pole.

The schematic above shows the celestial sphere with the celestial pole in the lower half. Lines of constant right ascension radiate out from the celestial pole and lines of constant declination approximate to circles around the celestial pole. For an example hardware limited polar mount the red line defines the reachable parts of the celestial sphere.

Points 1, 2, 3 and 10 are only reachable using “normal” declination values. Points 4 and 9 are reachable using “normal” and “through pole” declination values. Polar flip will work for points 4 and 9. Points 5, 6 and 8 are only reachable using “through pole” declination values. Point 6 is unreachable.

Mount Types screenshot
**Altitude Azimuth** – The altitude azimuth (AltAz) mount is a simple two-axis mount for supporting and rotating a telescope about two perpendicular axes: one vertical and the other horizontal. Celestial objects can only be tracked by simultaneously rotating both axes.

A celestial object’s right ascension and declination map to a unique azimuth and altitude for a given observatory location and time.

An Alt Az mount could move to the object’s azimuth and altitude by rotating clockwise or counterclockwise from the starting position. However, cable wrap constraints may not allow one of the rotation directions.

Most Alt Az mounts allow some azimuth movement in excess of 180 degrees from the zero position, usually North. Thus, there will be a range of azimuth positions around the South that can be reached in two ways.

An Alt Az flip will swap between these positions.

---

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [← 10. Troubleshooting](https://github.com/Principia4834/GreenSwampAlpaca/wiki/10.-Troubleshooting) · [Appendix B — File and Directory Locations →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Appendix-B-File-and-Directory-Locations)
