# 📦 Installation & Setup

## Requirements
* **Operating System**: Windows 10 (64-bit) or Windows 11
* **Permissions**: Administrator rights (required to modify `HKLM` registry paths, BCD parameters, and system power schemes)

---

## Download Options

Grab the latest release from the [GitHub Releases](https://github.com/akadraxx/tweakr/releases) page:

1. **Setup Installer (`Tweakr-Setup-x.x.x.exe`)**:
   * Installs Tweakr into your user app directory.
   * Creates Start Menu and Desktop shortcuts.
   * Auto-prompts for UAC elevation on launch.

2. **Portable Executable (`Tweakr-x.x.x.exe`)**:
   * Single standalone `.exe` binary.
   * Requires no installation; run directly from a USB drive or local folder.

---

## First Launch

1. Right-click the executable and select **Run as administrator** (or click **Yes** on the UAC prompt).
2. Tweakr will initialize its Electron IPC bridge and query your system's current live registry flags.
3. Once the dashboard opens, any active system optimizations will be automatically detected and highlighted.

---

## Verifying Tweaks

Tweakr writes directly to native Windows configurations. You can verify changes externally at any time:

* **Power Schemes**: Open PowerShell and run `powercfg /getactivescheme`
* **Display / MPO**: Check `HKLM\SOFTWARE\Microsoft\Windows\Dwm` (`OverlayTestMode`) in `regedit`
* **Kernel Timer (HPET)**: Check `bcdedit /enum` under `useplatformclock`

---

## Uninstallation