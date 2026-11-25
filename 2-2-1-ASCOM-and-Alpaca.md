### 2.1 ASCOM and Alpaca

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [2. Key Concepts](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts)

**ASCOM** (Astronomy Common Object Model) is the industry-standard interface specification for astronomy equipment. The traditional COM-based driver requires the driver software to be installed on every client PC.

**ASCOM Alpaca** uses HTTP/REST so compatible clients can communicate over the network. Green Swamp Alpaca Server implements the Alpaca Telescope interface and supports Alpaca UDP discovery. Some legacy ASCOM clients need an Alpaca-compatible chooser or bridge.

**Right ascension (RA)** and **declination (Dec)** describe a sky position. **Altitude** and **azimuth** describe a direction relative to the observer's horizon. Accurate site coordinates and time are important for converting between them. A GEM's **pier side** describes its pointing orientation; a meridian flip changes that orientation. **Home** is a reference position, while **park** is a selected position for stopping or storing the mount.

Guiding applications send short RA or Dec correction pulses. Backlash is mechanical play when an axis reverses; periodic error correction (PEC/PPEC) compensates for repeating errors in the mount's gearing when supported. Review the mount and guiding software documentation before changing these advanced settings.

---

[← Previous: Before moving a physical mount](https://github.com/Principia4834/GreenSwampAlpaca/wiki/1-Before-moving-a-physical-mount) | [Next: 2.2 Mount Types Supported →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-2-Mount-Types-Supported)
