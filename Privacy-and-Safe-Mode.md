# 🛡️ Privacy, Local Backup & Bubble Safe Mode

Bubble is **100% free** with **zero ads, zero accounts, zero paywalls, and zero analytics/tracking SDKs**. Every permission and data flow below is verified directly against [`AndroidManifest.xml`](https://github.com/AprionoN-Officials/Bubble-Android/blob/main/app/src/main/AndroidManifest.xml) and Bubble `v1.2.0` source code.

---

## 1. Declared Permissions & Why They Exist

| Permission | Purpose |
| :--- | :--- |
| `INTERNET` & `ACCESS_NETWORK_STATE` | Download on-demand ML Kit / Tesseract / PaddleOCR / Opus-MT language packs, optional ~3 KB public currency rate refresh in settings, check GitHub Releases for updates, and load visual search pages. |
| `SYSTEM_ALERT_WINDOW` | Optional overlay permission only when used outside `AccessibilityService` or `BubbleAssistantActivity`. |
| `BIND_VOICE_INTERACTION` / `BIND_ACCESSIBILITY_SERVICE` / `BIND_QUICK_SETTINGS_TILE` | System service bindings active **only** if you explicitly enable that trigger mode in Android settings. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`, `POST_NOTIFICATIONS` | Used strictly for the legacy Android 7–10 `MediaProjection` fallback (`MediaProjectionService`). |

> **Zero Broad Permissions in v1.2.0:** Bubble does **not** declare `QUERY_ALL_PACKAGES` or `REQUEST_INSTALL_PACKAGES`. The searchable Safe Mode Installed Apps Picker queries only standard launcher apps (`ACTION_MAIN` + `CATEGORY_LAUNCHER` `<queries>`), and app updates open official GitHub Releases transparently in your browser.

---

## 2. 100% Local Overlay Processing vs. Optional Network Actions

- **Processed 100% Locally On-Device:**
  - Full-screen snapshot capture (kept strictly in RAM).
  - 3-Engine Hybrid OCR (**ML Kit Multi-Script**, **PaddleOCR ONNX**, **Tesseract 5**), Script-First Language Identification, and Offline Translation (**ML Kit** & **Opus-MT INT8 ONNX Neural NMT**).
  - QR payload parsing (`QrCodeParser`), multi-line URL stitching (`ScreenLinkDetector`), Email/Phone/Unit/Temperature detection, and **Offline-First Currency Conversion** (using cached local rates—**never making network calls inside the overlay**).
  - Local **JSON Settings Backup (SAF)** (`SettingsBackupManager`) and **Privacy-Safe Diagnostic Logs** (`BubbleLogger`).
- **Optional External Network Actions (User-Initiated / Settings Only):**
  - Downloading ML Kit, Tesseract (`tessdata_fast`), PaddleOCR ONNX, or Opus-MT ONNX model packs (with a **`~30 MB` confirmation guard** for missing ML Kit models).
  - Optional ~3 KB public currency rate refresh (max once per 24h in settings).
  - Automatic GitHub Releases update checks (`api.github.com`, no tokens, ETag cached).
  - **Visual Search** sends only your cropped selection image to the search engine or app you explicitly choose.

---

## 3. Searchable Safe Mode App Picker, JSON Backup & Privacy-Safe Diagnostics

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/12-safemode-app-picker.png" alt="Safe Mode Installed Apps Picker" width="220" /><br />
      <sub>Searchable Safe Mode Installed Apps Picker (zero <code>QUERY_ALL_PACKAGES</code>)</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/13-diagnostic-logs.png" alt="Privacy-Safe Diagnostic Logs" width="220" /><br />
      <sub>Privacy-Safe Diagnostic Logs (technical metrics only — zero screen text)</sub>
    </td>
  </tr>
</table>

- **Bubble Safe Mode (Enabled by Default):** Protects banking apps, e-wallets, password managers, authenticators, and digital ID apps. Automatically halts scanning, recycles RAM bitmaps, and dismisses the overlay when an excluded app is in the foreground.
- **Passwords & `FLAG_SECURE`:** Skips password nodes (`isPassword == true` / password `InputType`) and strictly respects Android `FLAG_SECURE` windows without ever attempting to bypass them.
- **Local JSON Settings Backup (`#6`):** Export or restore all preferences (themes, custom engines, excluded apps, panel layout, detection toggles) via **More → Export / Import (`.json`)** using Android's Storage Access Framework—no cloud sync and no broad storage permissions.
- **Privacy-Safe Diagnostic Logs (`#13`):** Async 400-line local ring buffer recording **only technical telemetry** (OCR engine, latency, model download status, stack traces)—**never logging screen text, URLs, or images**. Viewable with **All / Errors** filters, Copy, Clear, and `.txt` SAF export.
- **Banking App Tip:** Some strict banking apps warn about *any* enabled third-party `AccessibilityService`. Use **Default Digital Assistant** mode and leave Accessibility disabled for maximum compatibility.
