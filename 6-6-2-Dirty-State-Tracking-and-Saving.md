### 6.2 Dirty-State Tracking and Saving

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [6. Settings Explorer In Depth](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth)

Any change you make to a setting is held in memory as a **working copy** and is not written to disk until you explicitly save. The tree indicates unsaved changes with:

- A small **amber dot badge** (●) next to any leaf group that has unsaved changes
- **Save** and **Reset** buttons that become available when changes are pending

**Save** writes the working copy to disk. **Reset** discards the selected working changes and reverts to the last saved state.

The selected group is marked dirty when its working settings differ from the saved copy. Device settings are saved per device, not as separate files for each group.

> **Warning:** Navigating away from a dirty (unsaved) node will show a confirmation dialog
> asking whether you want to discard changes. Confirm to continue navigating, or cancel to
> stay and save first.

---

[← Previous: 6.1 Tree Structure](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-1-Tree-Structure) | [Next: 6.3 Observatory Settings →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-3-Observatory-Settings)
