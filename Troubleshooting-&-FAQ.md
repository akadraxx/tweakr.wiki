# ❓ Troubleshooting & FAQ

Common questions, troubleshooting steps, and permission requirements for running Tweakr.

---

### 1. Why do my toggles reset or not stay enabled after relaunching?
Tweakr modifies system-level keys under `HKEY_LOCAL_MACHINE` and Boot Configuration Data (`bcdedit`). If the application is launched without administrative rights, Windows will silently ignore write requests. 

* **Fix**: Right-click `Tweakr.exe` (or your desktop shortcut) and choose **Run as administrator**.

---

### 2. Can applying these tweaks break my Windows installation?
No. All tweaks implemented in Tweakr use documented, standard Windows flags and settings. Toggling any switch back to its default state restores standard Windows behavior.

---

### 3. Why does High Performance say "Activated", but legacy Control Panel doesn't update?
The legacy Windows Control Panel power applet does not always poll or refresh its view dynamically. You can verify the currently active power scheme at any time by opening PowerShell or Command Prompt and running:

```powershell
powercfg /getactivescheme