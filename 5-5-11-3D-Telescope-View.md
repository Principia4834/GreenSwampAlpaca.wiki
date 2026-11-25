### 5.11 3D Telescope View

**2026-11-25 17:09**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [5. Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference)

**URL:** `/telescope-view/{deviceNumber}`

From **Control** → **Mount Info**, connect the selected telescope and choose **3D View**. The separate window shows a visual model driven by the reported axis positions, with a coordinate header.

![3D telescope view with model and toolbar](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/telescope-3d-view.png)

The toolbar provides **Save View**, **Center on Mount**, **Reset Camera** and **Options**. Options include model and background, colour, grid, cardinal directions and heading, as well as assembly support, mount, telescope and axis adjustments where applicable. Save the options to apply them.

![3D telescope view options](https://raw.githubusercontent.com/Principia4834/GreenSwampAlpaca/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/images/user-guide/telescope-3d-options.png)

The top row identifies the device and displays actual axis 1 and axis 2 angles; the header beneath shows RA, Dec, Az, Alt, LHA and LST. Drag the model view to change perspective and use the mouse wheel to zoom. **Save View** retains the camera view in this browser; **Center on Mount** recentres it and **Reset Camera** restores the camera. If compass heading is enabled, the numbered heading button shows the camera bearing; click it to face north.

#### Options cog: field reference

| Field | What it changes |
|---|---|
| **Telescope model** | Select a built-in model when **Use Assembly** is off. |
| **Background** | Choose North America, Heart or Rosette Nebula, M51, M33, star field or none. |
| **Model color** | Choose the displayed model colour. |
| **Show ground grid** | Show or hide the grid. |
| **Show cardinal directions / Cardinal size** | Show or hide direction labels; choose Small, Medium, Large or Extra Large when shown. |
| **Show compass heading** | Show or hide the clickable camera-bearing button. |
| **Use Assembly** | Switch from the built-in model selection to separate support, mount and optical tube choices; compatibility depends on alignment and mount selection. |
| **Support** | Choose small, medium or large tripod or pier in assembly mode. |
| **Mount** | Choose the visual mount model in assembly mode; it does not change the connected driver. |
| **Optical tube assembly / size** | Select the visual tube type and 50%, 75%, 100%, 125%, 150% or 200% size in assembly mode. |
| **RA / Dec axis adjustment** | Adjust displayed orientation by −90 to +90° in one-degree steps. This does not change the physical mount reference or alignment. |
| **Save Settings / Cancel** | Save applies and stores the selected viewer options in this browser; Cancel discards the dialog's pending choices. |

The model is a visual aid, not a collision detector. If the mount starts in an unknown position or its reference position is wrong, the displayed orientation may also be wrong. Always check the physical mount and its surroundings.

---

[← Previous: 5.10 Mount Control](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-10-Mount-Control) | [Next: 5.12 Display Preferences →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-12-Display-Preferences)
