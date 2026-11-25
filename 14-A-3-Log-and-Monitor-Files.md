### A.3 Log and Monitor Files

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [14. Appendix A — File and Directory Locations](https://github.com/Principia4834/GreenSwampAlpaca/wiki/14.-Appendix-A)

Log files record session activity, errors and mount communication according to the monitor settings. Review logs and exported archives for sensitive information before sharing them.

| Run mode | Default log folder |
|---|---|
| Windows interactive | `Documents\GreenSwamp\AlpacaServer` under the current user |
| Linux interactive | `~/GreenSwamp/AlpacaServer` |
| Service or settings-root override | `Logs` under the active settings root |

The Linux systemd unit also sends standard output and errors to the journal. The actual configured log path and logging options may differ; check **Monitor** or **Settings Explorer** → **Logging**.

---

[← Previous: A.2 User Configuration Files](https://github.com/Principia4834/GreenSwampAlpaca/wiki/14-A-2-User-Configuration-Files) | [Contents →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home)
