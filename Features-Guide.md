# ✨ Features Guide (Bubble v1.2.0)

All v1.2.0 screenshots and GIFs on this page are authentic captures from **Bubble Android v1.2.0** (`versionCode = 18`) running on **Infinix Hot 40 Pro (Android 13)** alongside Android 14 visual search/panel demos. High-clarity MP4 clips are available in [`docs/assets/v1.2/videos/`](https://github.com/AprionoN-Officials/Bubble-Android/tree/main/docs/assets/v1.2/videos) and the full visual guide is at [`docs/v1.2-Feature-Documentation.md`](https://github.com/AprionoN-Officials/Bubble-Android/blob/main/docs/v1.2-Feature-Documentation.md).

---

## 1. Material 3 Expressive 8-Tab Hub & Dedicated `Detection` Tab

Bubble v1.2.0 expands the scrollable top navigation bar to **8 segments** without a bottom navigation bar: **General**, **Translation**, **Search**, **Detection**, **Selection**, **Panel**, **Appearance**, and **More** — complete with cumulative `NEW` pills after version updates.

<table>
  <tr>
    <td width="40%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/previews/01-v12-8tabs-and-detection.gif" alt="8-Tab Navigation and Detection Tab" width="240" /><br />
      <sub>8-tab navigation &amp; dedicated Detection tab (v1.2.0)</sub>
    </td>
    <td width="60%" valign="top">
      <ul>
        <li><b>Real-time status card:</b> View Default Assistant, Accessibility, Capture mode, Visual Search readiness, offline language count, and overlay permission in <b>General</b>.</li>
        <li><b>Dedicated <code>Detection</code> tab:</b> Configure Auto-Scan QR, Smart Links, Email &amp; Phone detection, offline Unit/Temperature conversion, and offline-first Currency conversion cleanly in one place.</li>
        <li><b>Live interactive previews:</b> Selection shapes, Action Panel layout, Translation pipeline, and Themes update live right inside settings.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 2. Seamless Adaptive In-Place Translation, 3-Engine OCR & Neural NMT (ONNX)

Translate text directly over any app, manga, game, article, or image—offline once language packs are downloaded.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/previews/05-v12-live-overlay-adaptive-translation.gif" alt="Seamless Adaptive In-Place Translation" width="230" /><br />
      <sub>Adaptive In-Place Overlay (WCAG 4.5:1) &amp; Original toggle</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/previews/02-v12-offline-ocr-neural-nmt.gif" alt="Offline Languages, 3-Engine OCR and Neural NMT Manager" width="230" /><br />
      <sub>ML Kit, Tesseract 5, PaddleOCR ONNX &amp; Opus-MT Neural NMT</sub>
    </td>
  </tr>
</table>

- **Seamless Adaptive Overlay (`#7`):** Samples real median and vertical-gradient background pixels behind every text block and selects high-contrast text (`WCAG 4.5:1`) with `StaticLayout` auto-fitting so translations blend naturally into light cards, dark cards, and colored pills.
- **3-Engine Hybrid OCR (`#9`):**
  - **ML Kit Multi-Script (Default, Unbundled):** Automatically cascades across **Latin, Japanese (`日本語`), Korean (`한국어`), and Chinese (`中文`)**.
  - **PaddleOCR Mobile (`PP-OCRv4` ONNX):** Optional downloadable packs (5 packs + custom `.onnx`/`.txt` import) tuned for stylized game/comic text.
  - **Tesseract 5 (`.traineddata`):** Permanently built-in with one-tap `tessdata_fast` downloads and local file import.
- **Dual Offline Translators (`#10`, `#13`):**
  - **ML Kit On-Device Translation:** 59 offline languages (~30 MB each) with a **Model Download Confirmation Guard** before downloading missing packs.
  - **Optional Neural NMT (`Opus-MT INT8 ONNX`):** 8 quantized neural packs with pure-Kotlin SentencePiece `UnigramTokenizer`, automatic offline **English Pivot** (`JA → EN → ID`), and transparent ML Kit fallback.

---

## 3. Strict Inside-Selection Smart Detection, Auto QR & Unified `All (N) ▾` Popup

Every passive detector reads **strictly inside your active selection frame** at high cropped resolution—never leaking content outside your selection unless you explicitly tap **Full Screen**.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/previews/06-v12-live-overlay-smart-detection-popup.gif" alt="QR Auto-Scan, Smart Detection All Popup and Scoped Select Text" width="230" /><br />
      <sub>Auto QR → Unified <code>All (7) ▾</code> popup &amp; Scoped Select Text</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/17c-overlay-smart-detection-all-popup.png" alt="Unified Material 3 Expressive All Detected Items Popup" width="230" /><br />
      <sub>All Detected (7): Stitched URL, Email, Phone, 72°F → 22.2°C, Currency</sub>
    </td>
  </tr>
</table>

- **Auto-Scan QR (`QrCodeScanner` / `QrCodeParser`):** Prioritizes Indonesian **QRIS (EMVCo TLV)**, PayNow, DuitNow, PromptPay, UPI, **Wi-Fi QR** (1-tap Android 11+ connect), URLs, and vCards inside the selection.
- **Multi-Line Wrapped URL Stitching & OCR Repair:** Reassembles long URLs split across wrapped lines and repairs common OCR spacing glitches around schemes, dots, slashes, and `@` in emails.
- **Unified `All (N) ▾` Popup:** Dismissing the QR card (or selecting a non-QR region) displays detected items with a solid Material 3 Expressive **`All (N) ▾`** popup featuring live category filter chips (**All / Links / Email / Phone / Units / Currency**), per-row **Copy**, and **Copy All**.
- **Exact Offline Units & Offline-First Currency:** Instant local conversion for `°C/°F/K`, `km/mi`, `cm/in`, `kg/lb`, `mph/km/h`, `L/gal`, and 25+ currencies using bundled + cached local rates (never making network calls inside the overlay).

---

## 4. Multi-Engine Visual Search, Custom Delay, Firefox/Brave Custom Tabs & AdBlocker

Crop any object, illustration, or product on screen and run reverse image search across 7 built-in engines or your own custom engines.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/05-search-delay-adblock.gif" alt="Search Delay and AdBlocker" width="230" /><br />
      <sub>Custom delay (1s–10s / Custom) &amp; Built-In AdBlocker</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/09-overlay-visual-search-adblock.gif" alt="Visual Search Browser" width="230" /><br />
      <sub>In-app visual search browser returning cleanly to active app</sub>
    </td>
  </tr>
</table>

- **7 Built-in Engines + Custom Engines:** Google Lens, Yandex Images, TinEye, Bing Visual Search, SauceNAO, trace.moe, and Android *Open With* ([Custom Search Engines](Custom-Search-Engines)).
- **Browser Compatibility:** Supports **Firefox / Brave Custom Tabs**, System Default Browser, or Bubble's built-in AdBlocking WebView (`VisualSearchWebActivity`) that returns directly to your active app when closed.

---

## 5. Scoped Select Text, Safe Mode App Picker & Privacy-Safe Diagnostics

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/previews/03-v12-safemode-picker-diagnostics.gif" alt="Safe Mode Installed Apps Picker and Diagnostic Logs" width="230" /><br />
      <sub>Searchable Safe Mode App Picker &amp; Privacy-Safe Diagnostic Logs</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/18-overlay-scoped-select-text.png" alt="Scoped Select Text" width="230" /><br />
      <sub>Scoped Select Text with cyan-highlighted clickable URLs</sub>
    </td>
  </tr>
</table>

- **Scoped Select Text:** Extracts text strictly inside your selection frame (with auto-hiding empty action bar until text is tapped), highlights URLs in cyan for 1-tap **Copy Link** / **Open Link**, and skips password fields.
- **Safe Mode Installed Apps Picker:** Real-time searchable picker with real app icons (using standard `ACTION_MAIN` + `CATEGORY_LAUNCHER` `<queries>`, zero `QUERY_ALL_PACKAGES`).
- **Local JSON Settings Backup (SAF) & Privacy-Safe Diagnostics:** Export/restore all settings to local `.json` without cloud or storage permissions, and inspect technical-only logs (zero screen text or images).
