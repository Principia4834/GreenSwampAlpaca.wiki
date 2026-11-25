### 2.3 SkyWatcher and Simulator Modes

**2026-11-25 10:55**

[Contents](https://github.com/Principia4834/GreenSwampAlpaca/wiki/Home) · [2. Key Concepts](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2.-Key-Concepts)

The **Mount Type** field in Mount Configuration selects the driver backend for each device:

- **SkyWatcher** — Communicates with a physical SkyWatcher mount via a serial port using the SynScan/SkyWatcher binary protocol. Requires a COM port (RS-232 or USB-to-Serial adapter) to be configured.

- **Simulator** — A pure software simulation of any of the three mount types. The simulated mount tracks, slews, parks, and pulse-guides just as a real mount would, making it ideal for testing planetarium software integrations, developing automation scripts, or learning the application without any hardware.

Both modes are full Alpaca-compatible telescope devices. A single running instance of the server can host SkyWatcher devices and simulator devices at the same time.

---

[← Previous: 2.2 Mount Types Supported](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-2-Mount-Types-Supported) | [Next: 2.4 Multiple Mounts in Parallel →](https://github.com/Principia4834/GreenSwampAlpaca/wiki/2-2-4-Multiple-Mounts-in-Parallel)
