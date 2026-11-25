### 6.6 Telescope Device Settings

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [6. Settings Explorer In Depth](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth)

Each device has the following leaf groups. Groups marked *(hidden by default)* are only shown when the **Show Hidden** toggle is on.

| Group | Description |
|---|---|
| **Mount Configuration** | Device name, enabled flag, mount type, alignment mode, polar primary side, coordinate type, serial port, baud rate, backlash, encoders, custom gearing |
| **Observatory Configuration** | Per-device latitude, longitude, elevation, UTC offset, environmental inputs, GPS |
| **Tracking & Guiding** | Sidereal/lunar/solar/king tracking rates, RA offset, pulse guiding parameters, ST4 guide rate |
| **Home and Park** | Home axis positions (X/Y), auto-home positions, named park positions, active park selection |
| **Limits** | Hardware axis limits, tracking-limit actions, horizon GOTO limit and sync limits; GEM-specific flip and horizon tracking settings |
| **Optics** *(hidden)* | Aperture diameter, aperture area, focal length |
| **Performance & Tuning** *(hidden)* | Loop update interval, GOTO precision, trace logging |
| **PEC / PPEC** *(hidden)* | Periodic error correction and predictive PEC settings |
| **Hand Controller** *(hidden)* | HC speed, mode, flip behaviour, anti-backlash |

![Example telescope limits settings](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/settings-limits.png)

Review limits for your own mount and cables; the values in the illustration are not recommended settings for every installation.

---

[← Previous: 6.5 Logging Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-5-Logging-Settings) | [Next: 7.1 Adding a Device →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7-7-1-Adding-a-Device)
