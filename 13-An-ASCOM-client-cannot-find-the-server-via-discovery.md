### An ASCOM client cannot find the server via discovery

**2026-11-25 17:49**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [13. Troubleshooting](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13.-Troubleshooting)

- Ensure discovery is enabled under **Settings Explorer** → **Server Configuration** → **Alpaca Settings**.
- If the client is on the same machine, ensure **Allow Remote Access** is off (localhost only)
  or on (all interfaces) as appropriate.
- Check that no firewall is blocking UDP port 32227 (Alpaca discovery) or TCP port 31416.

---

[← Previous: The browser does not open automatically on startup](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13-The-browser-does-not-open-automatically-on-startup) | [Next: A SkyWatcher mount does not connect →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13-A-SkyWatcher-mount-does-not-connect)
