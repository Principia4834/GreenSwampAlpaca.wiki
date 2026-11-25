### 5.4 Monitor

**2026-11-25 17:47**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/monitor`

The page displays recent **Monitor Records** and an expandable **Logging Settings** panel.

![Monitor page showing records and logging controls](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/monitor.png)

The scrollable, monospaced buffer shows recent captured records. Controls:

| Button | Action |
|---|---|
| Clear (bin icon) | Empties the display buffer (does not affect the log file) |
| Copy to Clipboard | Copies the entire visible buffer as plain text |
| Reload Settings | Re-reads filter settings from disk |
| Write Buffer to File | (Fast Monitor mode only) Flushes the in-memory buffer to a log file |

**Logging Settings**
Expand the logging panel to adjust filters also available in Settings Explorer → Logging. Save changes with **Save**. The panel groups its controls into four rows:

- **Device** — Server Device, Telescope, UI and Other filters
- **Category** — subsystem categories such as Driver, Interface, Server, Mount and Alignment
- **Type** — Information, Data, Warning, Error and Debug filters
- **Logging** — Auto-start, Log Monitor, Log Session and Log Charting controls

Use **Quick Set Actions** to select filter categories or clear filters; see [Section 6.5](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-5-Logging-Settings#65-logging-settings). The Logging editor is a combined panel, not a set of separate tree leaves.

---

[← Previous: 5.3 Mount Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-3-Mount-Configuration) | [Next: 5.5 Settings Explorer →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-5-Settings-Explorer)
