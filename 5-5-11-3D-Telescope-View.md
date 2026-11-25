### 5.11 3D Telescope View

**2026-11-25 17:00**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/telescope-view/{deviceNumber}`

From **Control** → **Mount Info**, connect the selected telescope and choose **3D View**. The separate window shows a visual model driven by the reported axis positions, with a coordinate header.

![3D telescope view with model and toolbar](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/telescope-3d-view.png)

The toolbar provides **Save View**, **Center on Mount**, **Reset Camera** and **Options**. Options include model and background, colour, grid, cardinal directions and heading, as well as assembly support, mount, telescope and axis adjustments where applicable. Save the options to apply them.

![3D telescope view options](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/telescope-3d-options.png)

| Options group | What it changes |
|---|---|
| **Appearance** | Choose the background and model colour; toggle the grid, cardinal labels and heading. Cardinal size is available when labels are shown. The model selector is available when assembly mode is off. |
| **Mount composition** | Enable assembly mode to choose separate support, mount and telescope components and telescope size. These choices change the visualization, not the connected hardware. |
| **Axis adjustments** | Adjust the displayed RA and Dec orientation to suit the model. These visual adjustments do not establish the mount's physical position or correct alignment. |

**Save View** retains the current camera view; **Center on Mount** recentres it and **Reset Camera** restores the camera. The model is a visual aid, not a collision detector. If the mount starts in an unknown position or its reference position is wrong, the displayed orientation may also be wrong. Always check the physical mount and its surroundings.

---

[← Previous: 5.10 Mount Control](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-10-Mount-Control) | [Next: 5.12 Display Preferences →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-12-Display-Preferences)
