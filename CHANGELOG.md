# Changelog

## 1.0.2
* Added Send Print Dialog Zoom & Auto-Fit fix (Issue #649): scales the local Vue/Vite dialog to 80% to ensure Start Print and Send Only buttons are never cut off by high-DPI scaling.
* Added interactive keyboard zoom controls (Ctrl +, Ctrl -, Ctrl 0) directly inside the Send Print dialog.
* Added standalone utility `Fix_SendPrint_Dialog.bat` with auto-elevation (UAC) and custom zoom percentages.
* Added option `[6]` in `Avvia_SparkX_Optimizer.bat` for fast Send Print dialog patching.
* Ensured user and system presets (`sync_user_preset`) are always preserved to prevent custom filaments or profiles from being hidden.

## 1.0.1
* Added Cloud Presets Sync dialog and manual sync guidance.
* Added Windows Kernel Permanent High Priority integration via Image File Execution Options (IFEO).
* Added automated High Priority Desktop shortcut creator (Creality Print High Priority.lnk).
* Added real-time priority status detection in dashboard.

## 1.0.0
* Initial release of Creality-SparkX Optimizer.
* Added 1-Click full system optimization and automated backup mechanism.
* Implemented KLSIM kinematics patch for SPARKX and Creality machine profiles.
* Implemented WebView2 cache purger for slicer_webview_userdata.
* Added Creality.conf tuning for instant startup and background slice protection.
* Added High-Performance GPU registration.
* Added silent CLI mode for automated workflows.
