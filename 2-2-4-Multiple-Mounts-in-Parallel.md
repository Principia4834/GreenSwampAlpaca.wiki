### 2.4 Multiple Mounts in Parallel

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [2. Key Concepts](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts)

The server supports any number of telescope devices running concurrently, each identified by a unique integer **Device Number** (0, 1, 2, …). Each device:

- Has its own complete set of settings (serial port, alignment mode, limits, gearing, etc.)
- Appears as a separate Alpaca telescope endpoint:
  `http://{host}:{port}/api/v1/telescope/{deviceNumber}/...`
- Has its own tab in the **Mount Status** and **Mount Settings** pages
- Can be driven by one or more simultaneous ASCOM client connections independently

There is no theoretical limit to the number of devices; in practice it is limited by available serial ports (for SkyWatcher devices) or system resources (for simulator devices).

---

[← Previous: 2.3 SkyWatcher and Simulator Modes](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-3-SkyWatcher-and-Simulator-Modes) | [Next: 3.1 First Launch →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3-3-1-First-Launch)
