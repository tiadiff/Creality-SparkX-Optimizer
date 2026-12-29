# Why Creality Print 7.3 is slow and freezes

What the crash dumps and the logs of Creality Print `7.3.1.6378` show, and the reason for each fix of the [optimizer](../README.md).

In-depth reverse engineering of Creality Print 7.3 crash dumps and debug logs identified four critical architectural bottlenecks:

### 1. The Startup Lag: Embedded Chromium Home Page
* On launch, Creality Print initiates a local HTTP server on port `13667` and starts Microsoft Edge WebView2.
* It spawns over 15 `msedgewebview2.exe` helper processes to render the online Creality Cloud community feed, ads, and store before presenting the 3D slicing workspace.
* In addition, it reaches out to `api.crealitycloud.com` (`SyncUserPresets`) to query and download remote profiles, introducing network latency delays of 5 to 15 seconds.

### 2. The Slicer Divergence Bug: KLSIM `itersolve SC` diverged (`-nan(ind)`)
* In `SPARKX i7 0.4 nozzle.json`, the configuration parameter `"xy_step_dist": "0.0121875"` was enabled, activating Klipper's step compression solver (`itersolve_sc`) inside `CrealityPrint_Slicer.DLL`.
* At the same time, machine G-code profiles inject helical spiral arc commands:
  ```gcode
  G2 Z{z_after_toolchange + 0.4} I0.86 J0.86 P1 F10000
  M5001 G2 Z{layer_z + 0.4} I0.86 J0.86 P1 F20000
  ```
* KLSIM's Cartesian step compression solver cannot solve simultaneous XY circular arcs with Z helical lift and step compression. The solver mathematical approximation diverges, emitting:
  ```text
  [KLSIM] ERROR itersolve SC diverged: start=-nan(ind) end=-nan(ind) ... target=-12143.5 step_dist=0.0121875 line=12632
  ```
* Once coordinates become `NaN`, the elapsed time estimator overflows (`TOTAL END elapsed=484969041ms` ~ 134 hours) and all 16 CPU threads get stuck in an infinite busy-spin loop at 100% CPU, or the LOD generator attempts to allocate over 74 GB of virtual memory (`RequestedNewSize=74476407783` -> `std::bad_alloc` crash).

### 3. Background Slicing Race Condition (`auto_calculate: true`)
* With automatic background calculation enabled, any UI interaction or setting change triggers a slice job cancellation while worker threads are busy in KLSIM or infill calculation.
* This causes race conditions, thread deadlocks, and memory corruption (`0xc0000005` in `CrealityPrint_Slicer.DLL` or `0xc0000374` heap corruption in `ntdll.dll`).

### 4. 4.5+ GB of Orphaned WebView2 Profiles
* Located in `%LOCALAPPDATA%\Temp\slicer_webview_userdata`, Creality Print fails to reuse the primary profile if locked or corrupted (`active profile is occupied; using fallback profile`).
* Over time, dozens of duplicate profile directories accumulate (over 4.5 GB of dead cache), causing disk fragmentation and additional startup delays.
