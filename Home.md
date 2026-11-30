<div align="center">

<img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/logo/bubble-logo.png" alt="Bubble Logo" width="84" height="84" />

# Welcome to the Bubble Android Wiki

**Translate, detect, and search anything directly on your screen — without root.**
*Terjemahkan, deteksi, dan cari informasi apa pun langsung dari layar Android Anda — tanpa root.*

[![Version](https://img.shields.io/badge/Version-v1.2.0-2196F3?style=flat-square&logo=github)](https://github.com/AprionoN-Officials/Bubble-Android/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(API%2024%E2%80%9335)-3DDC84?style=flat-square&logo=android&logoColor=white)](Getting-Started)
[![Translate](https://img.shields.io/badge/Translate-Studio%201%3A1%20(v1.2.0)-0EA5E9?style=flat-square&logo=googletranslate&logoColor=white)](https://apriononurhakim.store/Bubble-Android/)
[![100% Free](https://img.shields.io/badge/100%25%20Free-No%20Ads%20%E2%80%A2%20No%20Trackers-7C5CFF?style=flat-square)](Privacy-and-Safe-Mode)

</div>

---

## 📚 Wiki Navigation / Daftar Panduan

| Page / Halaman | What You'll Learn / Ringkasan Isi |
| :--- | :--- |
| **[🚀 Getting Started](Getting-Started)** | APK installation (`arm64-v8a` `18.23 MB` / `armeabi-v7a` `16.77 MB`), seamless upgrade from `v1.1.1`, choosing trigger mode (Digital Assistant / Accessibility / Quick Settings), and downloading offline OCR & Neural NMT models. |
| **[✨ Features Guide (v1.2.0)](Features-Guide)** | Visual walkthrough of all v1.2.0 features: 8-Tab Hub (`Detection` tab), Seamless Adaptive In-Place Translation (`WCAG 4.5:1`), 3-Engine Hybrid OCR (ML Kit CJK + PaddleOCR ONNX + Tesseract 5), Opus-MT INT8 ONNX Neural NMT, Strict Inside-Selection Smart Detection + Unified `All (N) ▾` Popup, QR Scanner, Scoped Select Text, and Visual Search. |
| **[🎨 Personalization & Themes](Personalization-and-Themes)** | Customize 5 selection shapes, 4 stroke styles, Custom Action Panel (up to 7 tools with drag-to-reorder), Light / Dark / True AMOLED Black / Material You themes, and Full Arabic (`ar`) RTL UI. |
| **[🔍 Custom Search Engines](Custom-Search-Engines)** | Step-by-step guide (EN & ID) to add custom visual search engines, Android app package intents, and `{query}` selected-text search templates. |
| **[🛡️ Privacy, Backup & Safe Mode](Privacy-and-Safe-Mode)** | Transparent breakdown of declared permissions (zero `QUERY_ALL_PACKAGES`), local vs. external processing, RAM-only screenshots, `FLAG_SECURE`, searchable Safe Mode App Picker, Local JSON Settings Backup (SAF), and Privacy-Safe Diagnostic Logs. |
| **[🏗️ Architecture & Build](Architecture-and-Build)** | Package map, screen capture hierarchy, 3-engine OCR + offline Neural NMT pipeline, 90 JVM unit tests, and instructions to build Bubble v1.2.0 from source. |
| **[❓ Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | Common questions & fixes: upgrading from `v1.1.1`, banking apps, `FLAG_SECURE` screens, ML Kit `~30 MB` download guard, CJK OCR, PaddleOCR/Neural NMT, and privacy-safe diagnostic logs. |

---

## 🌟 Highlights of Bubble v1.2.0

<table>
  <tr>
    <td align="center" width="25%">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/04a-tab-detection-qr-email.png" alt="New Detection Tab" width="175" /><br />
      <sub><b>8-Tab Hub &amp; Detection Tab</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/16-overlay-adaptive-translation.png" alt="Seamless Adaptive In-Place Translation" width="175" /><br />
      <sub><b>Adaptive In-Place Overlay</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/17c-overlay-smart-detection-all-popup.png" alt="Unified All Detected Popup" width="175" /><br />
      <sub><b>Unified All (N) Popup</b></sub>
    </td>
    <td align="center" width="25%">
      <img src="https://raw.githubusercontent.com/AprionoN-Officials/Bubble-Android/main/docs/assets/v1.2/screenshots/14-arabic-rtl-general.png" alt="Full Arabic RTL Support" width="175" /><br />
      <sub><b>Full Arabic (AR · RTL)</b></sub>
    </td>
  </tr>
</table>

- **Seamless Adaptive In-Place Translation (`#7`):** Samples real background colors & gradients behind each text line with automatic `WCAG 4.5:1` contrast and `StaticLayout` fitting.
- **3-Engine Hybrid OCR + Offline Neural NMT (`#9`, `#10`):** Unbundled ML Kit (Latin + Japanese + Korean + Chinese), optional **PaddleOCR Mobile (`PP-OCRv4` ONNX)**, permanent **Tesseract 5**, and optional quantized **Opus-MT INT8 ONNX** with automatic offline English pivot (`JA → EN → ID`).
- **Strict Inside-Selection Smart Detection (`#5`, `#15`):** Dedicated **`Detection`** tab + unified **`All (N) ▾`** popup for QR/QRIS, multi-line stitched URLs, Email, Phone, exact offline Unit/Temperature conversions, and offline-first Currency conversion.
- **Privacy-First & Under 20 MB (`#6`, `#12`, `#13`, `#14`):** Searchable Safe Mode App Picker (zero `QUERY_ALL_PACKAGES`), local SAF `.json` settings backup, zero-screen-text diagnostic logs, and **`18.23 MB`** signed Release APK (`arm64-v8a`).

---

## 🌍 Community & Translation

- **🌐 Bubble Translation Studio (v1.2.0 Live 1:1 Previewer):** https://apriononurhakim.store/Bubble-Android/
- **💬 Official Telegram Group:** https://t.me/BubbleAndroid

## 🙌 Contributors / Kontributor

- **[Ardyan (@kouzen-neo)](https://github.com/kouzen-neo)** — Contributed the idea to update Bubble's UI to **Material You Expressive** *(pemberi ide pembaruan antarmuka ke Material You Expressive)*.
- **[Ultrate (@Ultrate)](https://github.com/Ultrate)** — Contributed the **Arabic (`ar` · `العربية`)** interface translation ([`#8`](https://github.com/AprionoN-Officials/Bubble-Android/issues/8)) *(kontributor terjemahan antarmuka Bahasa Arab RTL)*.
