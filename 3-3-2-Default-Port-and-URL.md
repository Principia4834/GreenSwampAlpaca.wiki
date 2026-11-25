### 3.2 Default Port and URL

**2026-11-25 17:49**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [3. Getting Started](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3.-Getting-Started)

| | Value |
|---|---|
| Default Alpaca port | **31416** |
| Local UI URL | `http://localhost:31416` |
| Alpaca base URL | `http://localhost:31416/api/v1/telescope/{deviceNumber}/` |
| Setup redirect (legacy) | `http://localhost:31416/setup/v1/Telescope/{deviceNumber}/setup` → redirects to Mount Configuration |

The port can be changed in **Settings Explorer** → **Server Configuration** → **Alpaca Settings**. A server restart is required for a port change to take effect.

To try the simulator, open **Control**, select its device tab and click the Connect icon at the lower right. If no simulator is configured, use **Add Telescope** as described in [Section 7](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7-7-1-Adding-a-Device#71-adding-a-device). After creating one, apply hot reload or restart to activate it. Once connected, explore the readouts and controls before connecting physical hardware.

---

[← Previous: 3.1 First Launch](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3-3-1-First-Launch) | [Next: 3.3 Connecting an ASCOM Client →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3-3-3-Connecting-an-ASCOM-Client)
