# Green Swamp Alpaca Server — User Guide

**2026-11-25 10:41**

This wiki mirrors the [user guide on master](https://github.com/Principia4834/GreenSwampAlpaca/blob/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/USER-GUIDE.md), dated 2026-11-25 10:31. Screenshots are linked to that same revision.

---

## Table of Contents

1. [Overview and Purpose](https://github.com/Principia4834/GreenSwampAlpaca/wiki/1.-Overview-and-Purpose#1-overview-and-purpose)
2. [Key Concepts](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts#2-key-concepts)
   - 2.1 [ASCOM and Alpaca](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts#21-ascom-and-alpaca)
   - 2.2 [Mount Types Supported](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts#22-mount-types-supported)
   - 2.3 [SkyWatcher and Simulator Modes](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts#23-skywatcher-and-simulator-modes)
   - 2.4 [Multiple Mounts in Parallel](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts#24-multiple-mounts-in-parallel)
3. [Getting Started](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3.-Getting-Started#3-getting-started)
   - 3.1 [First Launch](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3.-Getting-Started#31-first-launch)
   - 3.2 [Default Port and URL](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3.-Getting-Started#32-default-port-and-url)
   - 3.3 [Connecting an ASCOM Client](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3.-Getting-Started#33-connecting-an-ascom-client)
4. [Navigating the User Interface](https://github.com/Principia4834/GreenSwampAlpaca/wiki/4.-Navigating-the-User-Interface#4-navigating-the-user-interface)
   - 4.1 [Navigation Menu](https://github.com/Principia4834/GreenSwampAlpaca/wiki/4.-Navigating-the-User-Interface#41-navigation-menu)
5. [Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#5-page-reference)
   - 5.1 [Home](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#51-home)
   - 5.2 [Mount Status](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#52-mount-status)
   - 5.3 [Mount Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#53-mount-configuration)
   - 5.4 [Monitor](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#54-monitor)
   - 5.5 [Settings Explorer](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#55-settings-explorer)
   - 5.6 [Server Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#56-server-configuration)
   - 5.7 [Check Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#57-check-settings)
   - 5.8 [Axis Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#58-axis-chart)
   - 5.9 [Pulse Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#59-pulse-chart)
   - 5.10 [Mount Control](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#510-mount-control)
   - 5.11 [3D Telescope View](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#511-3d-telescope-view)
   - 5.12 [Display Preferences](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#512-display-preferences)
6. [Settings Explorer In Depth](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#6-settings-explorer-in-depth)
   - 6.1 [Tree Structure](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#61-tree-structure)
   - 6.2 [Dirty-State Tracking and Saving](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#62-dirty-state-tracking-and-saving)
   - 6.3 [Observatory Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#63-observatory-settings)
   - 6.4 [Server Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#64-server-configuration)
   - 6.5 [Logging Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#65-logging-settings)
   - 6.6 [Telescope Device Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#66-telescope-device-settings)
7. [Managing Telescope Devices](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7.-Managing-Telescope-Devices#7-managing-telescope-devices)
   - 7.1 [Adding a Device](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7.-Managing-Telescope-Devices#71-adding-a-device)
   - 7.2 [Removing a Device](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7.-Managing-Telescope-Devices#72-removing-a-device)
   - 7.3 [Device Settings Groups](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7.-Managing-Telescope-Devices#73-device-settings-groups)
8. [Mount Type Configuration Detail](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8.-Mount-Type-Configuration-Detail#8-mount-type-configuration-detail)
   - 8.1 [German Equatorial Mount (GEM)](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8.-Mount-Type-Configuration-Detail#81-german-equatorial-mount-gem)
   - 8.2 [Polar / Fork Equatorial Mount](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8.-Mount-Type-Configuration-Detail#82-polar--fork-equatorial-mount)
   - 8.3 [Alt-Azimuth Mount](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8.-Mount-Type-Configuration-Detail#83-alt-azimuth-mount)
9. [SkyWatcher Driver Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/9.-SkyWatcher-Driver-Configuration#9-skywatcher-driver-configuration)
10. [Simulator Mode](https://github.com/Principia4834/GreenSwampAlpaca/wiki/10.-Simulator-Mode#10-simulator-mode)
11. [Settings Files and Persistence](https://github.com/Principia4834/GreenSwampAlpaca/wiki/11.-Settings-Files-and-Persistence#11-settings-files-and-persistence)
12. [ASCOM Client Compatibility](https://github.com/Principia4834/GreenSwampAlpaca/wiki/12.-ASCOM-Client-Compatibility#12-ascom-client-compatibility)
13. [Troubleshooting](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13.-Troubleshooting#13-troubleshooting)
14. [Appendix A — File and Directory Locations](https://github.com/Principia4834/GreenSwampAlpaca/wiki/14.-Appendix-A#14-appendix-a--file-and-directory-locations)

---
