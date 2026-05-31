# Green Swamp Alpaca Server — User Guide

**2026-05-31 15:50**

---

**Green Swamp Alpaca Server** is a local-network telescope mount driver server built on the [ASCOM Alpaca](https://ascom-standards.org) open standard. It exposes one or more physical or simulated telescope mounts as Alpaca-compliant REST devices so that any ASCOM-aware planetarium, imaging, or automation application can connect to them over HTTP — no COM ports, no local driver installation required on the client machine.

---

## Table of Contents

1. [Overview and Purpose](1.-Overview-and-Purpose)
2. [Key Concepts](2.-Key-Concepts)
   - 2.1 ASCOM and Alpaca
   - 2.2 Mount Types Supported
   - 2.3 SkyWatcher and Simulator Modes
   - 2.4 Multiple Mounts in Parallel
3. [Getting Started](3.-Getting-Started)
   - 3.1 First Launch
   - 3.2 Default Port and URL
   - 3.3 Connecting an ASCOM Client
4. [Navigating the User Interface](4.-Navigating-the-User-Interface)
   - 4.1 Navigation Menu
5. [Page Reference](5.-Page-Reference)
   - 5.1 Home
   - 5.2 Mount Status
   - 5.3 Mount Settings
   - 5.4 Monitor
   - 5.5 Settings Explorer
   - 5.6 Alpaca Settings
   - 5.7 Check Settings
6. [Settings Explorer In Depth](6.-Settings-Explorer-In-Depth)
   - 6.1 Tree Structure
   - 6.2 Dirty-State Tracking and Saving
   - 6.3 Observatory Settings
   - 6.4 Server Configuration
   - 6.5 Logging Settings
   - 6.6 Telescope Device Settings
7. [Managing Telescope Devices](7.-Managing-Telescope-Devices)
   - 7.1 Adding a Device
   - 7.2 Removing a Device
   - 7.3 Device Settings Groups
8. [Mount Type Configuration Detail](8.-Mount-Type-Configuration-Detail)
   - 8.1 German Equatorial Mount (GEM)
   - 8.2 Polar / Fork Equatorial Mount
   - 8.3 Alt-Azimuth Mount
9. [SkyWatcher Driver Configuration](9.-SkyWatcher-Driver-Configuration)
10. [Simulator Mode](10.-Simulator-Mode)
11. [Settings Files and Persistence](11.-Settings-Files-and-Persistence)
12. [ASCOM Client Compatibility](12.-ASCOM-Client-Compatibility)
13. [Troubleshooting](13.-Troubleshooting)
14. [Appendix A — File and Directory Locations](14.-Appendix-A)

---

*Green Swamp Alpaca Server — User Guide — 2026-05-31 15:50*
