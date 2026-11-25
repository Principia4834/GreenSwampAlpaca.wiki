### 6.2 Dirty-State Tracking and Saving

**2026-11-25 17:25**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [6. Settings Explorer In Depth](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth)

Ordinary editor changes use a **working copy**. A dirty indicator and enabled **Save / Reset** show pending changes. Save writes the relevant backing settings object, not just the visible field: server configuration, all observatories, logging, or the selected device. Reset restores that object's last saved copy; it is not a factory reset. Selecting another node while the current node is dirty asks whether to discard the changes.

Some actions are exceptions: browser appearance and regional preferences apply independently, and **Copy to all devices** immediately saves affected device files after confirmation. Device add/delete also have their own dialogs and registration workflow. Do not rely on the current editor's Reset to undo those actions.

Saving a changed mount type, serial port, baud rate or alignment mode on a running mount can replace the device; connected clients are warned and must reconnect. Review physical position and settings before reconnecting. Some server changes, including port, require a server restart.

---

[← Previous: 6.1 Tree Structure](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-1-Tree-Structure) | [Next: 6.3 Observatory Settings →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-3-Observatory-Settings)
