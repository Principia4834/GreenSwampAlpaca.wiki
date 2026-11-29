[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [← Appendix A — Glossary](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Appendix-A-Glossary)

## Appendix B — File and Directory Locations

This appendix describes the principal application, configuration and log locations. Actual paths depend on installation, service mode and overrides.

---

### B.1 Application Binaries

The executable, supporting assemblies, and static web assets that make up the server itself.

#### Windows (MSI installer)

```windows
C:\Program Files\GreenSwamp\Alpaca Server\
  GreenSwamp.Alpaca.Server.exe          ← main executable
  *.dll                                  ← runtime assemblies
  appsettings.json                       ← built-in default settings (read-only)
  wwwroot\                               ← Blazor static web assets
```

The installer registers a Windows Service named **GreenSwampAlpacaServer** pointing at
`GreenSwamp.Alpaca.Server.exe` in the directory above.

#### Linux (.deb package)

```bash

/opt/greenswamp/alpaca-server/
  GreenSwamp.Alpaca.Server               ← main executable (chmod +x)
  *.dll                                  ← runtime assemblies
  appsettings.json                       ← built-in default settings (read-only)
  wwwroot/                               ← Blazor static web assets
```

The package installs a systemd unit at `/lib/systemd/system/greenswamp-alpaca.service`.
The service runs as the dedicated system account **greenswamp**.

#### macOS (DMG)

```bash
/Applications/
  GreenSwamp Alpaca Server.app           ← the application bundle
    Contents/MacOS/GreenSwampAlpacaLauncher   ← launcher started by the app and the launch agent
  Configure Background Startup.app       ← optional helper for the per-user launch agent
```

The application can be installed in `/Applications` or in your personal `~/Applications` folder. Enabling background startup with **Configure Background Startup** creates a per-user launch agent, `~/Library/LaunchAgents/com.greenswamp.alpaca.server.plist`, which starts the launcher with the `--service` option when you log in. See [macOS (DMG)](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3.5-macOS-DMG).

---

### B.2 User Configuration Files

The server places settings in a version subfolder under its settings root. Typical files include:

| File | Contents |
| --- | --- |
| `appsettings.server.user.json` | Server network, authentication and UI defaults |
| `devices.alpaca.user.json` | Registered Alpaca device metadata |
| `device-00.settings.json`, `device-01.settings.json`, … | Settings for each numbered telescope |
| `observatory.settings.json` | Observatory settings |
| `monitor.settings.user.json` | Monitor and logging settings |
| `chart.settings.user.json` | Chart display settings |
| `modelsets.settings.json`, `carousel.settings.json` | Model-set and carousel settings |

Default roots, before the version subfolder is appended:

| Run mode | Settings root |
| --- | --- |
| Windows interactive | `%AppData%\GreenSwampAlpaca` |
| Windows service | `%PUBLIC%\Documents\GreenSwampServer` |
| Linux interactive | `~/.config/GreenSwampAlpaca` |
| Linux systemd service | `STATE_DIRECTORY`, typically `/var/lib/greenswamp-alpaca`; otherwise the service user's `GreenSwampServer` folder or `/var/lib/greenswamp-alpaca` |
| macOS interactive | `~/.config/GreenSwampAlpaca` |
| macOS background startup (launch agent) | `~/GreenSwampServer` |

`--service-settings-path=<path>` takes precedence over `GREENSWAMP_SETTINGS_PATH`; either overrides the default root. A version subfolder is still used. Service and override logs are placed in a `Logs` subfolder of the root, not the version folder. Browser display and 3D-view preferences are not included in the server settings folder.

---

### B.3 Log and Monitor Files

Log files record session activity, errors and mount communication according to the monitor settings. Review logs and exported archives for sensitive information before sharing them.

| Run mode | Default log folder |
| --- | --- |
| Windows interactive | `Documents\GreenSwamp\AlpacaServer` under the current user |
| Linux interactive | `~/GreenSwamp/AlpacaServer` |
| macOS interactive | `~/GreenSwamp/AlpacaServer` |
| macOS background startup (launch agent) | `~/GreenSwampServer/Logs`; the launch agent's own output goes to `~/Library/Logs/GreenSwampAlpaca/` (`launchd.out.log` and `launchd.err.log`) |
| Service or settings-root override | `Logs` under the active settings root |

The Linux systemd unit also sends standard output and errors to the journal. On macOS a background launch agent's standard output and errors go to the launchd log files above. The actual configured log path and logging options may differ; check **Monitor** or **Settings Explorer** → **Logging**.

---

*Green Swamp Alpaca Server — User Guide — 2026-11-29 18:26*

---

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [← Appendix A — Glossary](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Appendix-A-Glossary)
