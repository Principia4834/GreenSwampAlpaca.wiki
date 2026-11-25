# Green Swamp Alpaca Server — User Guide

**2026-11-25 10:55**

This wiki mirrors the [user guide on master](https://github.com/Principia4834/GreenSwampAlpaca/blob/79db0250965f1cba336e8eb498a99620a46d32f7/GreenSwamp.Alpaca.Server/docs/USER-GUIDE.md). Screenshots use the same revision.

---

## Table of Contents

1. [Overview and Purpose](https://github.com/Principia4834/GreenSwampAlpaca/wiki/1.-Overview-and-Purpose#1-overview-and-purpose)
2. [Key Concepts](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts#2-key-concepts)
   - 2.1 [ASCOM and Alpaca](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-1-ASCOM-and-Alpaca#21-ascom-and-alpaca)
   - 2.2 [Mount Types Supported](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-2-Mount-Types-Supported#22-mount-types-supported)
   - 2.3 [SkyWatcher and Simulator Modes](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-3-SkyWatcher-and-Simulator-Modes#23-skywatcher-and-simulator-modes)
   - 2.4 [Multiple Mounts in Parallel](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-4-Multiple-Mounts-in-Parallel#24-multiple-mounts-in-parallel)
3. [Getting Started](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3.-Getting-Started#3-getting-started)
   - 3.1 [First Launch](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3-3-1-First-Launch#31-first-launch)
   - 3.2 [Default Port and URL](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3-3-2-Default-Port-and-URL#32-default-port-and-url)
   - 3.3 [Connecting an ASCOM Client](https://github.com/Principia4834/GreenSwampAlpaca/wiki/3-3-3-Connecting-an-ASCOM-Client#33-connecting-an-ascom-client)
4. [Navigating the User Interface](https://github.com/Principia4834/GreenSwampAlpaca/wiki/4.-Navigating-the-User-Interface#4-navigating-the-user-interface)
   - 4.1 [Navigation Menu](https://github.com/Principia4834/GreenSwampAlpaca/wiki/4-4-1-Navigation-Menu#41-navigation-menu)
5. [Page Reference](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5.-Page-Reference#5-page-reference)
   - 5.1 [Home](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-1-Home#51-home)
   - 5.2 [Mount Status](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-2-Mount-Status#52-mount-status)
   - 5.3 [Mount Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-3-Mount-Configuration#53-mount-configuration)
   - 5.4 [Monitor](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-4-Monitor#54-monitor)
   - 5.5 [Settings Explorer](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-5-Settings-Explorer#55-settings-explorer)
   - 5.6 [Server Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-6-Server-Configuration#56-server-configuration)
   - 5.7 [Check Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-7-Check-Settings#57-check-settings)
   - 5.8 [Axis Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-8-Axis-Chart#58-axis-chart)
   - 5.9 [Pulse Chart](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-9-Pulse-Chart#59-pulse-chart)
   - 5.10 [Mount Control](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-10-Mount-Control#510-mount-control)
   - 5.11 [3D Telescope View](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-11-3D-Telescope-View#511-3d-telescope-view)
   - 5.12 [Display Preferences](https://github.com/Principia4834/GreenSwampAlpaca/wiki/5-5-12-Display-Preferences#512-display-preferences)
6. [Settings Explorer In Depth](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6.-Settings-Explorer-In-Depth#6-settings-explorer-in-depth)
   - 6.1 [Tree Structure](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-1-Tree-Structure#61-tree-structure)
   - 6.2 [Dirty-State Tracking and Saving](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-2-Dirty-State-Tracking-and-Saving#62-dirty-state-tracking-and-saving)
   - 6.3 [Observatory Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-3-Observatory-Settings#63-observatory-settings)
   - 6.4 [Server Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-4-Server-Configuration#64-server-configuration)
   - 6.5 [Logging Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-5-Logging-Settings#65-logging-settings)
   - 6.6 [Telescope Device Settings](https://github.com/Principia4834/GreenSwampAlpaca/wiki/6-6-6-Telescope-Device-Settings#66-telescope-device-settings)
7. [Managing Telescope Devices](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7.-Managing-Telescope-Devices#7-managing-telescope-devices)
   - 7.1 [Adding a Device](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7-7-1-Adding-a-Device#71-adding-a-device)
   - 7.2 [Removing a Device](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7-7-2-Removing-a-Device#72-removing-a-device)
   - 7.3 [Device Settings Groups](https://github.com/Principia4834/GreenSwampAlpaca/wiki/7-7-3-Device-Settings-Groups#73-device-settings-groups)
8. [Mount Type Configuration Detail](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8.-Mount-Type-Configuration-Detail#8-mount-type-configuration-detail)
   - 8.1 [German Equatorial Mount (GEM)](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8-8-1-German-Equatorial-Mount-GEM#81-german-equatorial-mount-gem)
   - 8.2 [Polar / Fork Equatorial Mount](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8-8-2-Polar-Fork-Equatorial-Mount#82-polar--fork-equatorial-mount)
   - 8.3 [Alt-Azimuth Mount](https://github.com/Principia4834/GreenSwampAlpaca/wiki/8-8-3-Alt-Azimuth-Mount#83-alt-azimuth-mount)
9. [SkyWatcher Driver Configuration](https://github.com/Principia4834/GreenSwampAlpaca/wiki/9.-SkyWatcher-Driver-Configuration#9-skywatcher-driver-configuration)
10. [Simulator Mode](https://github.com/Principia4834/GreenSwampAlpaca/wiki/10.-Simulator-Mode#10-simulator-mode)
11. [Settings Files and Persistence](https://github.com/Principia4834/GreenSwampAlpaca/wiki/11.-Settings-Files-and-Persistence#11-settings-files-and-persistence)
12. [ASCOM Client Compatibility](https://github.com/Principia4834/GreenSwampAlpaca/wiki/12.-ASCOM-Client-Compatibility#12-ascom-client-compatibility)
13. [Troubleshooting](https://github.com/Principia4834/GreenSwampAlpaca/wiki/13.-Troubleshooting#13-troubleshooting)
14. [Appendix A — File and Directory Locations](https://github.com/Principia4834/GreenSwampAlpaca/wiki/14.-Appendix-A#14-appendix-a--file-and-directory-locations)

---
