# 🛡️ Privacy & Bubble Safe Mode

Bubble is **100% free** with **zero ads, zero accounts, zero paywalls, and zero analytics/tracking SDKs**. Every permission and data flow below is verified directly against [`AndroidManifest.xml`](https://github.com/AprionoN-Officials/Bubble-Android/blob/main/app/src/main/AndroidManifest.xml) and source code.

---

## 1. Declared Permissions & Why They Exist

| Permission | Purpose |
| :--- | :--- |
| `INTERNET` & `ACCESS_NETWORK_STATE` | Download on-demand ML Kit language packs, optional Tesseract `.traineddata` packs from GitHub, check GitHub Releases for updates, and load in-app visual search web pages. |
| `SYSTEM_ALERT_WINDOW` | Optional overlay permission only when used outside `AccessibilityService` or `BubbleAssistantActivity`. |
| `BIND_VOICE_INTERACTION` / `BIND_ACCESSIBILITY_SERVICE` / `BIND_QUICK_SETTINGS_TILE` | System service bindings active **only** if you explicitly enable that trigger mode in Android settings. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`, `POST_NOTIFICATIONS` | Used strictly for the legacy Android 7–10 `MediaProjection` fallback (`MediaProjectionService`). |

> **Zero Broad Permissions in v1.1.1:** Bubble does **not** declare `QUERY_ALL_PACKAGES` or `REQUEST_INSTALL_PACKAGES`. Instead, it uses explicit `<queries>` entries (Google Lens, Google App, supported QRIS payment apps, and `SEND`/`VIEW` intents) and opens official GitHub Releases directly in your browser.

---

## 2. Local On-Device vs. External Network Processing

- **Processed Locally On-Device:**
  - Full-screen snapshot capture (kept strictly in RAM).
  - OCR (`ML Kit Play Services` / custom `Tesseract 5`), Language Identification, and Offline ML Kit Translation (after model download).
  - Smart Link extraction (`ScreenLinkDetector`), QR payload parsing (`QrCodeParser`), and built-in visual search browser AdBlocker rules (`WebViewAdBlocker`).
- **External Network / Third-Party Apps:**
  - Downloading ML Kit offline language packs contacts Google servers.
  - Quick-downloading Tesseract packs fetches from GitHub (`tesseract-ocr/tessdata_fast`).
  - Automatic update checks query `api.github.com/repos/AprionoN-Officials/Bubble-Android/releases` (no tokens, ETag cached).
  - **Visual Search** sends only your cropped selection image to the search engine or app you explicitly choose.

---

## 3. Temporary Buffers & Automatic Cleanup

- **RAM-Only Full Screenshots:** Full-screen bitmaps stay strictly in RAM (`SessionSnapshotStore` / `BubbleOverlayController`) and are recycled immediately when the overlay closes.
- **5-Minute Temporary Crop TTL:** Cropped images for Visual Search or QR handoff are stored privately in `cacheDir/lens_temp/` via `TemporaryImageProvider` (`FileProvider`), automatically purged after **5 minutes**, cleared on app launch (`BubbleApp.onCreate`), and removable immediately via **More → Clear Cache**.
- **Zero Automatic Gallery Writes:** Bubble never saves screenshots to your gallery unless you explicitly tap **Save Image** or **Save QR**.

---

## 4. Bubble Safe Mode, Passwords & Banking Apps

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/screenshots/07-tab-more-privacy.png" alt="More Tab Safe Mode" width="220" /><br />
      <sub>Privacy &amp; Safe Mode under the More tab</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/screenshots/09-safe-mode-excluded.png" alt="Excluded Apps List" width="220" /><br />
      <sub>Editable Excluded Apps list (14 default sensitive packages)</sub>
    </td>
  </tr>
</table>

- **Enabled by Default:** Ships with **14 default excluded packages** covering common banking apps, e-wallets, password managers, authenticators, and digital ID apps—fully editable under **More → Excluded Apps (14)**.
- **Fail-Safe Halt:** Automatically stops scanning, recycles RAM bitmaps, and dismisses the overlay if an excluded app enters the foreground.
- **Password & `FLAG_SECURE` Respect:** Skips password nodes (`isPassword == true` / password `InputType`) and respects Android `FLAG_SECURE` windows without ever attempting to bypass secure screens.
- **Banking App Tip:** Some banking apps warn about *any* enabled third-party `AccessibilityService` at the OS level even when Bubble is idle. For best compatibility with strict banking apps, use **Default Digital Assistant** mode and leave Accessibility disabled unless needed.
