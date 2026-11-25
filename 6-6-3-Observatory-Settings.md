### 6.3 Observatory Settings

**2026-11-25 17:47**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [6. Settings Explorer In Depth](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth)

Select **Observatories** for the site list. **Add Observatory** opens a dialog with a unique name, latitude, longitude, elevation and UTC offset. Delete requires confirmation and the last site cannot be deleted. Add/delete changes are working-copy changes until saved; select a named site in the tree to edit it.

| Site field | Meaning |
|---|---|
| **Name** | A non-empty name unique among sites. |
| **Latitude / Longitude** | Decimal degrees, −90 to +90 and −180 to +180 respectively; north and east are positive. |
| **Elevation** | Metres above sea level, −500 to 9000. |
| **UTC Offset** | Hours relative to UTC, −14 to +14; for example, `1` means UTC+1. |
| **GPS / Cartes du Ciel** | Location-source connection settings and dialogs, described below. |

**Copy to all devices** asks for confirmation and immediately saves latitude, longitude, elevation, GPS port and GPS baud rate to every device. It is a copy, not a live link; later edits to the site do not propagate automatically. It does not copy UTC offset or every advanced GPS/CdC setting. This saves the complete device working copies, including any other pending device edits; review those before confirming.

#### GPS and Cartes du Ciel location sources

Both an observatory leaf and a telescope's **Observatory Configuration** provide these panels. GPS offers detected serial ports (or a text field for a port when none are detected) and baud rates **4800, 9600, 19200, 38400, 57600** and **115200**. **Show Hidden** reveals parity (**None, Odd, Even, Mark, Space**), stop bits (**None, One, OnePointFive, Two**), data bits (**5–8**), handshake (**None, XOnXOff, RequestToSend, RequestToSendXOnXOff**) and a timeout of **1–30 seconds**. Match these settings to the receiver rather than changing them experimentally. **Connect** reads a fix; the dialog displays NMEA type, latitude, longitude, altitude, GPS UTC, PC UTC and their difference when available. **Apply** copies the received location into the current working editor; **Cancel/Close** does not. Review the fix and save the editor. The time comparison does not set the computer clock.

For **Cartes du Ciel**, enter its server address and port and open **Connect**. With CdC running, **Fetch** displays its latitude, longitude and altitude beside the local values. The left arrow sends the local location to CdC immediately; the right arrow copies the CdC location to the current editor and closes the dialog. Save the editor to retain a copied-in location; Cancel cannot undo a location already sent to CdC.

---

[← Previous: 6.2 Dirty-State Tracking and Saving](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-2-Dirty-State-Tracking-and-Saving) | [Next: 6.4 Server Configuration →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-4-Server-Configuration)
