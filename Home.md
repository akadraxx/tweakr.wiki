# ⚡ Welcome to the Tweakr Wiki

**Tweakr** is an open-source, modern Windows optimization utility built on Electron and React. It provides an intuitive, telemetry-free dashboard to streamline system performance, lower DWM frame latency, manage kernel timers, and configure Windows power schemes.

---

### 📖 Navigation

* [[Installation & Setup]] — How to download, install, and run Tweakr.
* [[Optimization Modules]] — In-depth breakdown of Display, Power, Tweaks, and Advanced features.
* [[Architecture & Developer Guide]] — Electron main process, IPC bridge, and development setup.
* [[Troubleshooting & FAQ]] — Common issues, administrative permission requirements, and fixes.

---

### 🛡️ Core Philosophy

1. **Safety First**: Non-destructive optimizations that can be toggled back to Windows defaults at any time.
2. **True State Synchronization**: The UI never assumes state from memory; it actively polls the Windows Registry, BCD parameters, and power GUIDs on mount.
3. **Zero Bloat**: No background telemetry, no recurring updater services, and no bundled adware.