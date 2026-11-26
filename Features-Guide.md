# ✨ Features Guide (Bubble v1.1.1)

All screenshots and GIFs on this page are authentic captures from **Bubble Android v1.1.1** running on **Android 14 (Pixel 6)**. Higher-resolution `720×1600 @ 30 FPS` MP4 clips are available in [`docs/assets/v1.1/videos/`](https://github.com/AprionoN-Officials/Bubble-Android/tree/main/docs/assets/v1.1/videos).

---

## 1. Material 3 Expressive 7-Tab Hub

Bubble v1.1.1 organizes all settings into **7 top scrollable segments** without a bottom navigation bar: **General**, **Translation**, **Search**, **Selection**, **Panel**, **Appearance**, and **More**.

<table>
  <tr>
    <td width="40%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/01-tabs-navigation.gif" alt="7-Tab Navigation" width="240" /><br />
      <sub>7-tab top navigation with preserved scroll state</sub>
    </td>
    <td width="60%" valign="top">
      <ul>
        <li><b>Real-time status card:</b> View Default Assistant, Accessibility, Capture mode, Visual Search readiness, offline language count, and overlay permission in <b>General</b>.</li>
        <li><b>Core toggles upfront:</b> Switch App Interface Language (System / English / Indonesia), Default Action Mode, Auto-Scan QR, and Auto-Detect Links directly in <b>General</b>.</li>
        <li><b>Live interactive previews:</b> Selection shapes, Action Panel layout, and Themes update live right inside settings.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 2. Live On-Screen Translation & Offline Models

Translate text directly over any app, game, article, or image—offline once language packs are downloaded.

<table>
  <tr>
    <td width="40%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/07-overlay-live-translation.gif" alt="Live Translation EN to ID" width="240" /><br />
      <sub>Live EN → ID translation &amp; Original ↔ Translated toggle</sub>
    </td>
    <td width="60%" valign="top">
      <ul>
        <li><b>31 downloadable ML Kit languages:</b> Download only the languages you need (~30 MB each) and reclaim storage with <b>Delete Unused Models</b>.</li>
        <li><b>Quality Modes:</b> <b>Fast</b> (lowest latency), <b>Accurate</b> (OCR contrast preprocessing), and <b>Natural</b> (full context cleanup).</li>
        <li><b>Context Reconstruction Profiles:</b> <b>General</b>, <b>Literal</b>, <b>Natural</b>, and <b>Manga / Game</b> (merges speech bubbles, handles vertical CJK right-to-left columns, and fixes hyphenated line breaks).</li>
        <li><b>Custom Tesseract 5 OCR:</b> Import local <code>.traineddata</code> files or quick-download 10 official <code>tessdata_fast</code> packs.</li>
        <li><b>Clean reading view:</b> Bottom controls automatically hide when translated overlays appear; tap <b>Original</b>, <b>Copy</b>, or <b>Menu</b> from the top bar.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 3. Multi-Engine Visual Search, Custom Delay & Built-In Browser AdBlocker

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

- **Built-in Engines:** **Google Lens**, **Yandex Images**, **TinEye**, **Bing Visual Search**, **SauceNAO**, **trace.moe**, and Android **Open With**.
- **Custom Search Delay:** Select `1s`, `2s`, `5s`, `7s`, `10s`, or enter any custom number of seconds before auto-launching search after releasing a selection. Touching any handle cancels the timer immediately.
- **Built-In Browser AdBlocker:** Locally blocks ad networks and intrusive popups inside Bubble's built-in visual search WebView (`VisualSearchWebActivity`) without breaking image uploads.
- **Clean Return Flow:** Closing Bubble's built-in visual search browser returns you directly to the app you were using instead of pulling you back into Bubble's settings dashboard.
- **Image Optimization:** Pick **Original**, **Balanced**, or **Data Saver** presets, max resolution, compression quality, and output format (`Auto / PNG / JPEG / WebP`).

---

## 4. Full-Screen Selection (`Full Screen`) & 5 Selection Shapes

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/06-overlay-fullscreen-selection.gif" alt="Full Screen Selection" width="230" /><br />
      <sub>One-tap Full Screen selection (still adjustable before scanning)</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/03-selection-shapes-preview.gif" alt="Selection Shapes" width="230" /><br />
      <sub>5 shapes &amp; 4 border styles with live preview</sub>
    </td>
  </tr>
</table>

- **Full-Screen Selection (`Full Screen`):** Expands the selection box to cover the entire screen **without** immediately firing a scan—so you can fine-tune edges or corners first and then tap Translate, Search Image, or Select Text.
- **5 Selection Shapes:** **Rectangle**, **Rounded**, **Ellipse**, **Freeform** (Bezier-smoothed lasso), and **Custom Curved**.
- **4 Border Styles:** **Solid**, **Dashed**, **Dotted**, and **Dash-Dot**, with unified non-rectangular masking shared across OCR and Visual Search.

---

## 5. Smart Link Detection (`X.com` / URLs) & Automatic QR Scanner

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/08-overlay-smart-link-xcom.gif" alt="Smart Link X.com" width="230" /><br />
      <sub>Detects X.com &amp; web links with Open / Copy quick card</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/10-overlay-auto-qr-scan.gif" alt="Auto QR Scanner" width="230" /><br />
      <sub>Automatic QRIS / Wi-Fi / URL QR code scanner</sub>
    </td>
  </tr>
</table>

- **Smart Link Detection (`ScreenLinkDetector`):** Automatically detects `http://`/`https://` URLs and public domains including **`X.com`** and **`fb.watch`** across apps like Facebook and Chrome, displaying a non-blocking **"Link found. Open link?"** quick card (**Open Link** / **Copy Link**).
- **Automatic QR Scanner:** Automatically scans QR codes on screen via unbundled ML Kit Barcode Scanning without opening Google Lens:
  - **Payment QR:** Indonesian **QRIS (EMVCo TLV)**, PayNow, DuitNow, PromptPay, UPI, and e-Wallet URIs (with installed payment app picker, *Open With*, or *Save QR* to `Pictures/BubbleQR`).
  - **Wi-Fi QR:** 1-tap Android 11+ connect (`ACTION_WIFI_ADD_NETWORKS`) + password copy.
  - **URLs, Contacts (vCard/MECARD), Email, Phone, SMS & Plain Text.**
- **Priority Rule:** QR code cards always take priority over link cards so quick cards never overlap.

---

## 6. Full-Screen Select Text Mode

<table>
  <tr>
    <td width="40%" align="center">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.1/previews/11-overlay-select-text.gif" alt="Full Screen Select Text" width="240" /><br />
      <sub>Tap-to-select across 41 detected text blocks on Android 14</sub>
    </td>
    <td width="60%" valign="top">
      <ul>
        <li><b>Copy from anywhere:</b> Extract text from images, posters, games, or restricted app views without opening Google Lens.</li>
        <li><b>Tap individual blocks or Select All:</b> Instantly <b>Copy</b>, <b>Translate</b>, or <b>Web Search</b> your selection.</li>
        <li><b>Link-aware highlighting:</b> Detected URLs inside Select Text are visually highlighted and clickable, turning <b>Web Search</b> into <b>Open Link</b> and offering <b>Copy Link</b>.</li>
      </ul>
    </td>
  </tr>
</table>
