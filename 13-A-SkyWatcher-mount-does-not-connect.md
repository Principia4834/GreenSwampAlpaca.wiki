### A SkyWatcher mount does not connect

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [13. Troubleshooting](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13.-Troubleshooting)

- Verify the COM port in Device Manager matches the value in Mount Configuration.
- Try baud rate 9600 first; some newer mounts and hand controllers use 115200.
- Check that no other application (e.g. EQMod, Cartes du Ciel direct serial) is holding the
  COM port open.
- Enable the **Monitor** page and set Driver and Mount category filters on to see detailed
  serial communication messages.

---

[← Previous: An ASCOM client cannot find the server via discovery](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13-An-ASCOM-client-cannot-find-the-server-via-discovery) | [Next: Settings appear to have been reset or lost →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13-Settings-appear-to-have-been-reset-or-lost)
