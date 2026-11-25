### 6.1 Tree Structure

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [6. Settings Explorer In Depth](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth)

The settings tree has three levels:

```
Section
  └- Group (leaf node — clicking shows the editor)
```

The top-level sections are:

| Section | Description |
|---|---|
| **Observatory** | Shared physical site properties (latitude, longitude, elevation, UTC offset) |
| **Logging** | Monitor filter settings — device, category, message type filters and log file targets |
| **Server Configuration** | HTTP server behaviour, network binding, authentication, identity |
| **Telescope Devices** | Per-device mount settings, one section per registered device |

Select the **Telescope Devices** section to show the Device Manager card for adding, removing or applying device changes. Expand a device and select a leaf group to edit its settings.

**Toolbar controls:**

| Control | Action |
|---|---|
| Expand All (↕ icon) | Opens all tree nodes |
| Collapse All (↕ icon) | Closes all tree nodes |
| Search box | Filters the tree to matching group names |
| Show Hidden (toggle) | Reveals advanced groups normally hidden from casual use (Optics, PEC/PPEC, Performance & Tuning, Hand Controller) |

---

[← Previous: 5.12 Display Preferences](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-12-Display-Preferences) | [Next: 6.2 Dirty-State Tracking and Saving →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-2-Dirty-State-Tracking-and-Saving)
