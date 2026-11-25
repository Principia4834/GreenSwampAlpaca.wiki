### A.1 Application Binaries

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [14. Appendix A — File and Directory Locations](https://github.com/Principia4834/GreenSwampAlpaca/wiki/14.-Appendix-A)

The executable, supporting assemblies, and static web assets that make up the server itself.

#### Windows (MSI installer)

```
C:\Program Files\GreenSwamp\Alpaca Server\
  GreenSwamp.Alpaca.Server.exe          ← main executable
  *.dll                                  ← runtime assemblies
  appsettings.json                       ← built-in default settings (read-only)
  wwwroot\                               ← Blazor static web assets
```

The installer registers a Windows Service named **GreenSwampAlpacaServer** pointing at
`GreenSwamp.Alpaca.Server.exe` in the directory above.

#### Linux (.deb package)

```
/opt/greenswamp/alpaca-server/
  GreenSwamp.Alpaca.Server               ← main executable (chmod +x)
  *.dll                                  ← runtime assemblies
  appsettings.json                       ← built-in default settings (read-only)
  wwwroot/                               ← Blazor static web assets
```

The package installs a systemd unit at `/lib/systemd/system/greenswamp-alpaca.service`.
The service runs as the dedicated system account **greenswamp**.

---

[← Previous: The 3D model is missing or looks wrong](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13-The-3D-model-is-missing-or-looks-wrong) | [Next: A.2 User Configuration Files →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/14-A-2-User-Configuration-Files)
