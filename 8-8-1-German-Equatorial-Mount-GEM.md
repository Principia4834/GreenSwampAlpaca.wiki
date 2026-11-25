### 8.1 German Equatorial Mount (GEM)

**2026-11-25 17:00**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [8. Mount Type Configuration Detail](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8.-Mount-Type-Configuration-Detail)

Select **Alignment Mode: German Equatorial (GEM)** in Mount Configuration.

A GEM can point to the same region of sky from either side of the pier. A meridian flip changes its orientation to help maintain clearance as the sky moves.

In **Limits**, review the GEM flip angle, tracking limit after the flip angle, horizon limits and the selected actions. The available action can be warning only, stop tracking or park; do not assume the mount will stop unless the selected configuration calls for it. Configure a safe park position before choosing a park action. Coordinate flip timing with your automation client, and supervise and test it on the actual equipment.

The flip angle is expressed in degrees around the meridian, while the tracking allowance is an additional angular amount past that angle. As a rough planning aid, one degree corresponds to about four minutes of sidereal motion; this is not a clearance guarantee. Flip behaviour also depends on the mount's pointing and the client command. The legacy [flip explanation](https://greenswamp.org/manual/flips) provides background, but its suggested desktop settings are not universal settings for this application or your equipment.

The Status page reports the current pier side alongside RA/Dec. Sync restrictions, including **No Sync Past Meridian**, are also available in Limits.

---

[← Previous: 7.3 Device Settings Groups](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7-7-3-Device-Settings-Groups) | [Next: 8.2 Polar / Fork Equatorial Mount →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8-8-2-Polar-Fork-Equatorial-Mount)
