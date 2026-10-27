# ⚙️ Optimization Modules

Tweakr categorizes system modifications into focused sections to give you full control over low-level Windows features, input response, and power delivery.

---

## 1. Display & GPU (`/display`)

| Feature | Target Registry / Command | Details & Impact |
| :--- | :--- | :--- |
| **Disable MPO** | `HKLM\SOFTWARE\Microsoft\Windows\Dwm`<br>`OverlayTestMode = 5` | Multi-Plane Overlay can cause Desktop Window Manager (DWM) stuttering, black screen flashes, and multi-monitor refresh rate mismatch issues. Disabling it restores smooth frame presentation. |
| **Enable HAGS** | `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers`<br>`HwSchMode = 2` | Hardware-Accelerated GPU Scheduling offloads high-frequency scheduling tasks directly to dedicated GPU scheduling processors, lowering CPU driver latency. |

---

## 2. Power & Energy Plans (`/power`)

Tweakr interfaces directly with the native Windows `powercfg` utility to activate and duplicate power profiles without requiring the legacy Control Panel:

* **Balanced**: Standard Windows profile that dynamically scales CPU clock speeds based on current workload.
* **High Performance**: Locks CPU core states to avoid clock drop latencies and prevents power throttling.
* **Ultimate Performance**: Duplicates and activates the OEM workstation profile to eliminate sleep state transition delays and micro-latencies.

---

## 3. Advanced Kernel & Timers (`/advanced`)

* **High Precision Event Timer (HPET)**:
  * **Command**: `bcdedit /set useplatformclock true/false`
  * **Function**: Enforces consistent query timing across CPU cores, reducing micro-stutter and frame pacing inconsistencies in latency-sensitive games.
* **Large System Cache**:
  * **Registry**: `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\LargeSystemCache`
  * **Function**: Directs the Windows kernel to allocate larger working-set buffers for the file system cache, reducing disk read overhead.

---

## 4. System Tweaks & Latency (`/tweaks`)

* **Nagle's Algorithm (TCP No Delay)**:
  * Disables packet coalescing delays (`TcpAckFrequency = 1` and `TCPNoDelay = 1`) across active network interfaces for faster packet transfer and lower input latency in online games.
* **Mouse Acceleration Curve**:
  * Applies a linear 1:1 transfer curve in `HKCU\Control Panel\Mouse` to ensure physical mouse movements translate to raw cursor speed without OS smoothing or acceleration.